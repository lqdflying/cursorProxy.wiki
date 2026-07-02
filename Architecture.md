# Architecture

## How It Works

### Request / response flow

Single base URL **`/v1`**: each chat request carries a **`model`** (for example `claude-sonnet-4-6`). The proxy validates **`CURSORPROXY_API_KEY`**, maps the model name to the correct provider (DeepSeek / Kimi / MiniMax / MiMo / GLM / Azure OpenAI / Azure Anthropic), strips the `cursorproxy/` prefix, merges cached provider-specific reasoning into assistant messages, **converts images to text descriptions** when the target model lacks native vision (DeepSeek, MiniMax M2.x, text-only MiMo variants, and GLM-5.2), and calls the upstream with **`DEEPSEEK_API_KEY` / `KIMI_API_KEY` / `MINIMAX_API_KEY` / `MIMO_API_KEY` / `GLM_API_KEY` / `AZURE_FOUNDRY_API_KEY`** from the environment (never from Cursor).

```mermaid
flowchart TB
    subgraph turnN [Turn N]
        C1["Cursor"]
        Px["Proxy"]
        Prep["Validate proxy key route by model inject from KV convert images"]
        Up["Provider API"]
        KV[("KV Redis")]
        Vis["Vision API<br/>MiniMax VL-01"]
        C2["Cursor"]
    end

    C1 -->|"POST /v1 JSON model messages proxy auth"| Px
    Px --> Prep
    Prep -->|"images? → describe"| Vis
    Vis -->|"text descriptions"| Prep
    Prep -->|"HTTPS env upstream Bearer"| Up
    Up -->|"JSON or SSE with reasoning fields"| Px
    Px -->|"strip and cache by conversation hash"| KV
    Px -->|"content without reasoning"| C2

    subgraph turnN1 [Turn N+1]
        C3["Cursor"]
        Py["Proxy"]
        Up2["Provider API"]
    end

    C3 -->|"POST /v1 same pattern"| Py
    KV -->|"read merge into assistant messages"| Py
    Py -->|"HTTPS env upstream Bearer"| Up2
```

**Turn N:** Cursor sends the proxy secret and model. The proxy checks the client, resolves the host from the model string, injects prior-turn reasoning from KV when present, forwards with the server-side provider key, then strips the provider's reasoning field from the response and writes it to KV. For streaming responses, reasoning is also snapshotted during the stream so very fast follow-up requests can still recover it.

**Turn N+1:** The proxy reads KV and injects stored reasoning into the right assistant slots before calling the provider again. DeepSeek, Kimi, MiMo, and GLM use `reasoning_content`; MiniMax requests are sent with `reasoning_split: true` and use `reasoning_details`. MiMo requests always include `thinking: { type: "enabled" }` from the proxy. GLM requests default to `thinking: { type: "enabled", clear_thinking: false }` when the client omits thinking config; if a GLM KV miss leaves prior assistant reasoning unavailable, the proxy logs the miss, avoids placeholder reasoning, and flips `clear_thinking: true` for that request. Kimi K2.x models (`kimi-k2.7-code`, `kimi-k2.6`, `kimi-k2.5`) are sanitized in shared `lib/kimi.js` before reasoning injection — same code path on Vercel, EdgeOne, and Docker. If a follow-up arrives while the previous turn is still finishing, the proxy briefly retries cache reads before treating the reasoning as missing. A successful re-inject logs `[cursorProxy:proxy] INJECT_SUMMARY` with `hits: ≥1` in production; `INJECT_RECOVERED` means a retry won after an initial KV miss, not a normal cache hit.

> [!NOTE]
> MiniMax can embed thinking as `<think>` tags in `content` by default. The proxy forces split reasoning so thinking is returned as `reasoning_details`, hidden from Cursor, cached, and injected on the next turn. MiniMax M2.x images are converted to text descriptions through the vision bridge, like DeepSeek, text-only MiMo variants, and GLM-5.2. MiniMax M3, MiMo multimodal models, Kimi, Azure models, and allowlisted visual GLM models keep native image parts.

### Azure-specific bridges

**Azure OpenAI — `previous_response_id` chaining:** Azure OpenAI Responses API supports server-side conversation state. After every successful turn the proxy saves the response ID to KV under `azresp:conv:<hash>`; on the next turn it sends only new input items plus `previous_response_id`, and Azure replays prior reasoning server-side. This avoids resending the full conversation history (and re-paying for reasoning tokens) on every turn.

**OpenAI-Compatible Responses mode — `oairesp:` chaining:** When `OPENAICOMPAT_WIRE_API=responses` is set on the `openaicompat` provider, the same chaining machinery runs against a distinct KV namespace (`oairesp:`) scoped by the upstream base URL + model + user. Cursor keeps calling `/v1/chat/completions`; the proxy remaps to upstream `/v1/responses`, converts `messages`→`input` while preserving compatible string message content, normalizes existing structured `{type:"text"}` parts to Responses-legal text part types, chains via `previous_response_id` when the gateway supports HTTP replay, and maps Responses output/SSE back to Chat Completions. A 5xx from a gateway that rejects mixed function/custom Responses tools can trigger one compatibility retry without native `custom`/`apply_patch` tools. A gateway that rejects HTTP `previous_response_id` as WebSocket-only is retried stateless with full input and marked stateless-only for the current process. See [Compatible Providers — Responses API Mode](https://github.com/lqdflying/cursorProxy/wiki/Compatible-Providers#responses-api-mode).

> [!NOTE]
> Reasoning bridge re-injection is **skipped** for Azure providers — Azure Anthropic rejects `reasoning_content` ("Extra inputs are not permitted") and Azure OpenAI preserves reasoning server-side via response chaining instead.

**Azure Anthropic — Claude adaptive-thinking cache:** When `thinking: { type: "adaptive" }` is set, Claude returns multi-block content arrays containing `thinking` / `redacted_thinking` blocks. The proxy extracts and caches these blocks under `claude_thinking:asst:<hash>` (separate hash function with typed-canonical content normalization, since Cursor mutates message content format between turns) and re-injects them into prior assistant messages on the next turn. Without this, Claude re-reasons from scratch every turn, doubling token cost.

**Format adapters:** Cursor speaks OpenAI Chat Completions everywhere. For Azure providers the proxy:
- Maps request bodies (`messages` ↔ `input`, `instructions` ↔ `system`, OpenAI tool format ↔ Anthropic tool format, `max_tokens` ↔ `max_output_tokens`).
- Maps non-streaming responses (Anthropic content blocks → OpenAI `choices[0].message`, Responses `output[]` → OpenAI Chat Completions shape).
- Maps SSE streams (Anthropic named events / Responses named events → OpenAI `choices[0].delta` chunks, with `[DONE]` injected at termination).

### TLS / encryption flow

```mermaid
flowchart TB
    subgraph Outside["Outside Vercel"]
        C["Cursor"]
        D["Provider"]
    end

    subgraph Inside["Inside Vercel"]
        VT["TLS Terminate<br/>decrypt HTTPS → plaintext"]
        P["api/proxy.js<br/>reads & modifies JSON"]
        VE["TLS Encrypt<br/>plaintext → HTTPS"]
    end

    C -->|"HTTPS<br/>encrypted"| VT
    VT -->|"plaintext JSON<br/>proxy Authorization"| P
    P -->|"plaintext JSON<br/>provider Authorization + modified body"| VE
    VE -->|"HTTPS<br/>encrypted"| D
```

- **Two independent TLS connections** — no plaintext ever travels the public internet.
- Vercel's edge infrastructure handles TLS termination (decrypt) and re-encryption (encrypt) around the Edge Function.
- The proxy sees the request/response body in plaintext **only inside Vercel's sandbox** (required to modify the JSON).
- Cursor sends only the **proxy** secret to your deployment; **upstream** keys are added inside the proxy and never go to the browser.

---

## Additional Notes

- Supports both streaming (`text/event-stream`) and non-streaming responses.
- `GET /v1/models` is served locally from `CURSORPROXY_MODELS`, returning IDs with a `cursorproxy/` prefix for client model discovery.
- **Azure OpenAI alias `cursorproxy/gpt-general`** resolves to a real Azure deployment chosen via `AZURE_OPENAI_GENERAL_ALIAS_TARGET` so operators can retarget without touching every Cursor user's settings. The alias is invisible upstream (request body uses the resolved deployment) but preserved in every response chunk's `model` field. `AZURE_OPENAI_GENERAL_REASONING_EFFORT` overrides the global reasoning effort only for alias requests. See [Configuration → Azure OpenAI alias](Configuration#azure-openai-alias-cursorproxygpt-general).
- Caches provider-specific reasoning even when the stream ends without an explicit `[DONE]` frame.
- **Vision descriptions are cached by image hash** in KV (default TTL: 2 h, controlled by `KV_TTL_SECONDS`) — pasting the same screenshot twice only calls the vision API once.
- Built on the [Vercel Edge Runtime](https://vercel.com/docs/functions/edge-functions) — no cold-start penalty (Vercel deployment).
- On **EdgeOne Pages**, Cloud Functions run on 3200+ global edge nodes via EdgeOne's distributed infrastructure, with built-in KV storage at the edge.
- **Legacy URL prefixes** (`/deepseek/v1`, `/kimi/v1`, `/minimax/v1`, `/mimo/v1`, `/glm/v1`) still work if you prefer a fixed provider per base URL; they do **not** bypass `CURSORPROXY_API_KEY` when it is configured.
- **Reasoning cache scope** is per `CURSORPROXY_API_KEY` client secret when that env var is set; otherwise all clients share the `anon` cache bucket (fine for solo local dev only).

## Files

```
api/proxy.js                    Main handler — auth, routing, sanitizer orchestration,
                                reasoning + thinking injection, vision bridge,
                                upstream fetch, non-stream + streaming SSE pipeline
lib/auth.js                     checkProxyAuth, extractProxySecret, jsonErrorResponse
lib/models.js                   Model ID parsing, provider routing, /v1/models discovery
lib/cache.js                    Hashing helpers — conversationHash (raw),
                                normalizedConversationHash (typed canonical for
                                Claude thinking), sha256ImageHash, cacheScopeUserId
lib/reasoning.js                Reasoning bridge + Claude thinking injection orchestrator
lib/azure-openai.js             Azure OpenAI Responses API — body sanitizer,
                                tool format normalizer, response/SSE mappers
lib/azure-anthropic.js          Azure Anthropic Messages API — body sanitizer,
                                input remap, content-type fix, response/SSE mappers
lib/glm.js                      GLM / ZHIPU request sanitizer — model casing,
                                token limit remap, tool streaming, thinking defaults
lib/vision-bridge.js            convertImagesToText — flatten image_url parts,
                                bounded-concurrency vision calls, KV caching
lib/vision.js                   Upstream vision HTTP call (MiniMax VL-01 / OpenAI)
lib/kv.js                       KV abstraction (Redis / Upstash / EdgeOne Pages KV)
lib/logger.js                   createLogger(tag) factory — single source of truth
                                for DEBUG gating in extracted modules
server.js                       Node.js HTTP adapter (Docker / self-hosted)
                                — only place ioredis is imported
Dockerfile                      Docker image definition
.github/workflows/docker.yml    CI — build & push to DockerHub on every commit
vercel.json                     Vercel path rewrites
cloud-functions/                EdgeOne Pages Cloud Functions (file-based routing)
  shared/proxy.js               Shared setup utility (process.env shim, URL rewriting, KV warmup)
  v1/[[default]].js             Unified /v1/* handler (model-based routing)
  deepseek/v1/[[default]].js    Legacy /deepseek/v1/* handler
  kimi/v1/[[default]].js        Legacy /kimi/v1/* handler
  minimax/v1/[[default]].js     Legacy /minimax/v1/* handler
  mimo/v1/[[default]].js        Legacy /mimo/v1/* handler
  glm/v1/[[default]].js         Legacy /glm/v1/* handler
  azure-openai/v1/[[default]].js     Legacy /azure-openai/v1/* handler
  azure-anthropic/v1/[[default]].js  Legacy /azure-anthropic/v1/* handler
package.json                    Package descriptor
```

> [!IMPORTANT]
> `api/proxy.js` is the only Vercel API function. It imports shared helpers from `lib/`, and the same proxy stack is used by EdgeOne Pages Cloud Functions and Docker. Keep `api/proxy.js` and `lib/*.js` edge-safe: no `node:*` imports, no `ioredis`, no Buffer-only APIs. Use `TextEncoder` / `TextDecoder` / `crypto.subtle` / `Request` / `Response`. Only `server.js` (Docker-only) is allowed to import Node-specific modules.

## License

MIT
