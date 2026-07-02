# Development

## Architecture Overview

- `api/proxy.js` — Main entry; Vercel Edge Function and shared logic for Docker / EdgeOne. Holds the `PROVIDERS` map and the streaming SSE pipeline. Must stay safe for the Edge Runtime: no Node.js built-ins, no `ioredis` imports.
- `lib/auth.js`, `lib/models.js`, `lib/cache.js`, `lib/reasoning.js`, `lib/kimi.js`, `lib/glm.js`, `lib/azure-openai.js`, `lib/azure-anthropic.js`, `lib/vision-bridge.js`, `lib/vision.js`, `lib/kv.js`, `lib/logger.js` — Helper modules. All edge-safe.
- `lib/kv.js` — KV abstraction supporting three backends. **Never import `ioredis` here.**
- `server.js` — Node.js HTTP adapter for Docker. Imports `ioredis` here only, then injects it via `setKvDriver()`.
- `vercel.json` — URL rewrites; every new provider route must have a matching entry here.
- `cloud-functions/*/v1/[[default]].js` — EdgeOne Pages Cloud Function route handlers. One file per provider path + unified `/v1` handler.
- `cloud-functions/shared/proxy.js` — Shared EdgeOne setup utility: `process.env` shim, KV binding registration, URL rewriting, KV warmup.

The codebase uses **ES modules** (`"type": "module"` in package.json). Always use `import`/`export`, never `require()`.

> [!IMPORTANT]
> **Edge-safety hard rules** for `api/proxy.js` and every shared helper in `lib/`:
>
> - Never import `ioredis` — KV access goes through `lib/kv.js` only (`kvGet` / `kvSet`).
> - Never import `node:*` built-ins (`node:http`, `node:crypto`, `node:buffer`, …).
> - No Buffer-only APIs. Use `TextEncoder` / `TextDecoder` / `crypto.subtle` / `Request` / `Response`.
> - `export const config = { runtime: "edge" }` in `api/proxy.js` is required for Vercel — do **not** remove it.
> - Default export of `proxy.js` (`handler(req)`) is consumed by Vercel, `server.js` (Docker), and `cloud-functions/shared/proxy.js`. Do not rename or change its signature.

---

## Adding a New Upstream Provider

> [!IMPORTANT]
> Provider routing is replicated in **seven** places. All seven must be updated together — missing any one of them either breaks routing for that provider or leaks routing for it on a deployment surface that wasn't updated.

1. **`api/proxy.js` — `PROVIDERS` map**
   ```js
   newprovider: {
     url:  process.env.UPSTREAM_NEWPROVIDER || "https://api.newprovider.com",
     host: "api.newprovider.com",
     apiKeyEnv: "NEWPROVIDER_API_KEY",
     authHeaderName: "authorization",
     authHeaderPrefix: "Bearer ",
   },
   ```

2. **`vercel.json` — rewrite rule**
   ```json
   { "source": "/newprovider/v1/:path*", "destination": "/api/proxy?provider=newprovider&path=:path*" }
   ```

3. **`server.js` — `ROUTES` array**
   ```js
   { pattern: /^\/newprovider\/v1\/(.+)$/, provider: "newprovider" },
   ```

4. **`cloud-functions/<provider>/v1/[[default]].js`** — EdgeOne Pages route handler:
   ```js
   import { handleProxyRequest } from "../../shared/proxy.js";
   export function onRequest(context) {
     return handleProxyRequest(context, "newprovider");
   }
   ```

5. **`providerFromModel()` in `lib/models.js`** — add prefix matching so unified `/v1` requests with the new model auto-route:
   ```js
   if (m.startsWith("newprovider")) return "newprovider";
   ```

6. **`README.md`** — env table: document `NEWPROVIDER_API_KEY` and `UPSTREAM_NEWPROVIDER`.

7. **`.env.example`** — add `NEWPROVIDER_API_KEY` and a commented `UPSTREAM_NEWPROVIDER`.

### Reasoning handling

Reasoning helpers live in `lib/reasoning.js`, **not** `api/proxy.js`. If the new provider exposes reasoning outside `content`:

- Update `reasoningField()`, `readReasoning()`, `serializeReasoning()`, `updateStreamReasoning()` for the new field name.
- Add the provider key to the `reasoningProviders` set inside `injectStoredReasoning()` if its assistant turns must carry reasoning back upstream.
- DeepSeek, Kimi, MiMo, and GLM use `reasoning_content` (string); MiniMax uses `reasoning_details` (structured) sent with `reasoning_split: true`. MiMo gets `thinking: { type: "enabled" }` injected by the proxy. GLM defaults to `thinking: { type: "enabled", clear_thinking: false }`, but flips `clear_thinking: true` on KV miss instead of injecting placeholder reasoning. Kimi K2.x request sanitization lives in `lib/kimi.js` (`sanitizeKimiBody`); GLM request sanitization lives in `lib/glm.js` (`sanitizeGlmBody`). Both run through shared `api/proxy.js` on every platform.
- Anthropic and Azure OpenAI are intentionally **excluded** from `reasoningProviders` — they reject `reasoning_content`. Azure OpenAI uses server-side `previous_response_id` chaining instead.
- **Observability:** When prior assistant turns are injected, `lib/reasoning.js` emits one always-on `[cursorProxy:proxy] INJECT_SUMMARY` (aggregate `hits` / `misses` / `recovered`). `INJECT_MISS` and `INJECT_RECOVERED` (aggregate) also use the proxy tag. `INJECT_RECOVERED` per index and a duplicate `INJECT_SUMMARY` on `[cursorProxy:reasoning]` are `DEBUG` only.

### Vision support

- If the provider never accepts inline images, extend `requiresVisionBridge()` in `api/proxy.js` to return `true` for that provider key (same as DeepSeek, MiniMax M2.x, MiMo text-only variants, and GLM-5.2).
- For providers with mixed model capabilities (like MiMo), gate on `bareModel` inside `requiresVisionBridge()` — multimodal models pass images through; text-only models use the bridge.
- Vision orchestration (`lib/vision-bridge.js`) and the upstream HTTP call (`lib/vision.js`) need no changes for a new provider.

---

## KV Caching Rules

The proxy uses five distinct KV key prefixes (all defined in `lib/cache.js`). Mixing them up — or changing the hash input of one without bumping its scope — silently breaks the corresponding feature.

| Prefix | Purpose | Hash function | Scope |
|---|---|---|---|
| `conv:<sha…>` | Reasoning bridge for DeepSeek / Kimi / MiniMax / MiMo / GLM | `conversationHash()` — raw `JSON.stringify(messages.slice(0, upTo))` | `providerKey + ":" + apiKeyHash` |
| `claude_thinking:asst:<sha…>` | Claude adaptive-thinking cache (Azure Anthropic) | `"claude_thinking:" + normalizedConversationHash()` — `normalizedConversationHash` uses typed-canonical content (`{t}`, `{i}`, `{u}`, `{r}`) so format mutations between turns don't break the key. The `asst:` sub-prefix comes from the hash function's own prefix; the full KV key is always `claude_thinking:asst:<sha>`. | `providerKey + ":" + apiKeyHash` |
| `azresp:conv:<sha…>` | Azure OpenAI `previous_response_id` chaining | `conversationHash()` of the full input array | `providerKey + ":" + AZURE_OPENAI_RESPONSE_CACHE_VERSION + ":" + resourceOrEndpoint + ":" + resolvedDeployment + ":" + apiKeyHash`. The resource (`AZURE_OPENAI_ENDPOINT \|\| AZURE_FOUNDRY_RESOURCE`) and the resolved deployment name are both included so retargeting an alias like `gpt-general`, switching deployments mid-conversation, or rotating the Azure resource each yield a fresh cache bucket — no stale `previous_response_id` is ever replayed against a deployment/resource that no longer holds it. The version tag (`v7` as of v2.3.5) lets a deploy invalidate orphaned IDs wholesale without touching reasoning caches. |
| `oairesp:conv:<sha…>` | OpenAI-compatible Responses mode (`OPENAICOMPAT_WIRE_API=responses`) `previous_response_id` chaining | `conversationHash()` of the full input array (same hash function as `azresp:`, distinct prefix) | `"openaicompat" + ":" + OPENAICOMPAT_RESPONSE_CACHE_VERSION + ":" + upstreamBase + ":" + resolvedModel + ":" + apiKeyHash`. `upstreamBase` is the normalized upstream base URL (origin + path, trailing slashes and trailing `/v1` stripped — **not** hostname only, so path-based gateways like `https://gw/tenantA/v1` vs `/tenantB/v1` don't collide). The version tag (`v1`) is distinct from Azure's `v7` so a deploy can invalidate one without touching the other. |
| `img:<sha…>` | Vision-bridge image-description cache | `sha256ImageHash()` over the data URI / URL | (none — image content is identity) |

> [!CAUTION]
> Any change to the input of a hash function silently invalidates **all previously cached values** under that prefix until the cache naturally repopulates. Before changing what feeds into a hash:
> 1. Trace the full lifecycle — write key vs. read key — to confirm they will still match across deploys.
> 2. If unavoidable, accept that cached keys from the prior deploy are orphaned (or bump the scope tag for that prefix).
> 3. Prefer creating a **new** hash function with a **new** key prefix over mutating an existing one — this is exactly why `normalizedConversationHash` (`asst:`) was added separately rather than reworking `conversationHash` (`conv:`).

- The `scope` prefix is **mandatory** — it prevents cross-provider and cross-user cache collisions.
- Default TTL is **7200 seconds (2 hours)** (`KV_TTL_SECONDS`). Only change this if there is a clear product reason.
- `kvGet` / `kvSet` must never throw — all backends catch errors silently to keep the proxy non-blocking.
- `api/proxy.js` must **never** import `ioredis` directly; it must call only `kvGet` / `kvSet` from `lib/kv.js`.

---

## Security Rules

- **No secrets in source code.** All API keys, tokens, and URLs are environment variables. Use `process.env.VAR_NAME`.
- **API keys are never logged.** Only a 16-character SHA-256 prefix of the Authorization header is used as a cache scope identifier (`apiKeyHash`).
- **Upstream `host` header** must always be overridden before forwarding — never forward the client's `Host`. For most providers the value is `new URL(provider.url).hostname` (so `UPSTREAM_*` overrides match Token Plan / regional endpoints), then `PROVIDERS[].host`, then the resolved request URL. Azure Foundry Kimi uses the resolved request URL hostname instead.
- **Strip hop-by-hop headers** before forwarding: `content-length`, `transfer-encoding`, `accept-encoding` are deleted and `accept-encoding: identity` is set explicitly.
- Do not add new environment variables that store raw API keys in vercel.json or any committed file.

---

## Deployment Notes

### Vercel (Edge, default)

Required env vars: `KV_URL`, `KV_TOKEN`, plus whichever provider keys you use (`DEEPSEEK_API_KEY`, `KIMI_API_KEY`, `MINIMAX_API_KEY`, `MIMO_API_KEY`, `GLM_API_KEY`, `AZURE_FOUNDRY_API_KEY` + `AZURE_FOUNDRY_RESOURCE`). See [[Configuration]] for the full env table.

- The connect-phase `AbortController` timeout in `api/proxy.js` (default 15 s, `UPSTREAM_CONNECT_TIMEOUT_MS`) applies on both Vercel and Docker. The Vercel-only behavior is the `PRESTREAM_BUDGET_MS` guard, gated on `process.env.VERCEL`, which fails fast with a `504 prestream_timeout` if vision + reasoning injection take longer than ~22 s — Vercel kills the function at ~25 s otherwise.
- `export const config = { runtime: "edge" }` in `api/proxy.js` is required for Vercel Edge deployment; do not remove it.

### Docker

- Pass `REDIS_URL=redis://redis:6379` to use local Redis. Upstash (`KV_URL` + `KV_TOKEN`) is also supported.
- The `ioredis` client is created in `server.js` and injected via `setKvDriver()`. This pattern must be preserved so `proxy.js` remains Edge-safe.
- Health check endpoint: `GET /health` → `200 ok`.

### EdgeOne Pages

EdgeOne Pages Cloud Functions live in the `cloud-functions/` directory with file-based routing. Each file exports an `onRequest(context)` handler.

- **KV variable binding:** defaults to `cursorproxy_kv` — override via `EDGEONE_KV_BINDING` env var. Create and bind the namespace in the EdgeOne console, then `edgeone pages deploy .`.
- **`cloud-functions/shared/proxy.js`** provides:
  - `setupEdgeOneCompatibility(context)` from `lib/edgeone.js` — shims `process.env` from `context.env` and registers the KV binding before `api/proxy.js` is loaded.
  - `rewriteEdgeOneProxyUrl(req, provider)` from `lib/edgeone.js` — rewrites incoming URLs to `/api/proxy?provider=X&path=Y` format.
  - A best-effort KV warmup before dynamically importing `api/proxy.js`, which avoids transient cold-start KV misses on EdgeOne.
- Each route handler in `cloud-functions/*/v1/[[default]].js` imports `handleProxyRequest()` from the shared wrapper.
- EdgeOne KV supports native `expirationTtl`; `lib/kv.js` still keeps backward-compatible unwrapping for old `{v, e}` cache values.
- No Dockerfile, `server.js`, or external Redis is needed for EdgeOne deployment.

---

## Code Style

- **ES modules only** — `import`/`export`, top-level `await` is allowed (Node 18+, Edge Runtime).
- **No external dependencies in `api/proxy.js` or `lib/`** — keep the edge bundle minimal. New shared utilities belong in `lib/` only if they have no Node-only imports.
- Async iteration (`for await`) over request body chunks is the established pattern in `server.js`; keep it consistent.
- Use `crypto.subtle.digest("SHA-256", …)` for hashing — it is available in both Edge Runtime and Node 18+. Do not add a crypto npm package.
- For new modules, import `createLogger(tag)` from `lib/logger.js` — it returns `{ log, diag }` with the standard `[cursorProxy:<tag>]` prefix and shared `DEBUG` gating.

### Logging conventions

Every log line follows `[cursorProxy:<module>] TITLE arg1 arg2 …`. There is one tag per concern:

| Tag | Source file(s) | Purpose |
|---|---|---|
| `[cursorProxy:proxy]` | `api/proxy.js`, plus aggregate summaries from `lib/reasoning.js`; sanitizer diagnostics from `lib/kimi.js` and `lib/glm.js` | **Always-on:** REQ, RES, THINKING, CONVERTED_IMAGES, INJECT_SUMMARY, INJECT_MISS, INJECT_RECOVERED (aggregate), KIMI_BODY_SANITIZED, KIMI_TOOL_CHOICE_FIXED, GLM_BODY_SANITIZED, GLM_TOOL_CHOICE_FIXED. **DEBUG only:** START, RESOLVED, MODEL_*, UPSTREAM_*, STREAM_*. Azure chaining: PREV_RESP_ID_FOUND/MISS, CACHE_AZ_RESP_ID, INPUT_CHAIN, MESSAGES_TO_INPUT, STREAM_AZ_RESP_ID. Azure alias: AZURE_ALIAS_RESOLVED, AZURE_ALIAS_UNCONFIGURED. |
| `[cursorProxy:reasoning]` | `lib/reasoning.js` | Reasoning bridge internals (DEBUG): per-index INJECT_RECOVERED, duplicate INJECT_SUMMARY, Claude thinking lookup/miss/inject details. |
| `[cursorProxy:azure-openai]` | `lib/azure-openai.js` | Body sanitization: AZURE_BODY_SANITIZED, REASONING_EFFORT (with `source: alias\|global\|openaicompat_env\|client` and `alias: <name>\|(none)` for precedence audit), OPENAICOMPAT_REASONING_EFFORT_INVALID, TOOLS_FIXED, TOOLS_SHAPE, TOOL_CHOICE_SHAPE, APPLY_PATCH_TOOL_SHAPE (fires only when an apply-patch-shaped tool is in the request, broken out by `custom`/`native`/`function` variant). |
| `[cursorProxy:azure-anthropic]` | `lib/azure-anthropic.js` | INPUT_REMAPPED, ANTHROPIC_CONTENT_FIXED, ANTHROPIC_THINKING, ANTHROPIC_EFFORT. |
| `[cursorProxy:vision]` | `lib/vision.js`, `lib/vision-bridge.js` | VISION_BATCH, VISION_CONVERTED, VISION_ERROR. |
| `[cursorProxy:kv]` | `lib/kv.js` | KV backend selection + read/write diagnostics. |
| `[cursorProxy:server]` | `server.js` | Docker-only: per-request access log + Redis lifecycle. |

> [!IMPORTANT]
> **Do not change the REQ / RES message format or its `[cursorProxy:proxy]` tag.** Production observability dashboards filter on this tag, and the `provider:` and `ms:` fields are relied on by log aggregators.

> [!CAUTION]
> Two-tier log functions:
>
> - `diag()` — **always-on**. Visible in production on every platform.
> - `log()` — gated on `DEBUG === "true"`. Use for verbose internals only.
>
> **Never** gate `diag()` on `process.env.VERCEL`, and **never** add unconditional `console.log` to hot paths — every request goes through `proxy.js`. Never log API keys; only the 16-character SHA-256 prefix of the Authorization header (`apiKeyHash`) may appear.
