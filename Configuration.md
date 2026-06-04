# Configuration

## Environment Variables

| Variable | Required | Description |
|---|---|---|
| `CURSORPROXY_API_KEY` | **Recommended** (required for production) | Secret the client sends as `Authorization: Bearer …` or `x-api-key`. If unset, the proxy does **not** authenticate clients (local dev only). |
| `CURSORPROXY_MODELS` | No | Comma- or newline-separated **bare model IDs** (no prefix). `GET /v1/models` returns them as `cursorproxy/<id>` for client discovery. Duplicates are removed. |
| `DEEPSEEK_API_KEY` | Yes, when routing to DeepSeek | Upstream DeepSeek API key (server-side only) |
| `DEEPSEEK_REASONING_EFFORT` | No | DeepSeek thinking effort. Default: `high`. Also accepts `max`. |
| `KIMI_API_KEY` | Yes, when routing to Kimi | Upstream Kimi API key. For Azure Foundry Kimi routed through the `kimi` provider, set this to the Azure Foundry key |
| `MINIMAX_API_KEY` | Yes, when routing to MiniMax | Upstream MiniMax API key |
| `MIMO_API_KEY` | Yes, when routing to MiMo | Upstream Xiaomi MiMo API key ([platform.xiaomimimo.com](https://platform.xiaomimimo.com)) |
| `AZURE_FOUNDRY_API_KEY` | Yes, when routing to Azure Foundry | Upstream Azure Foundry API key (used as `api-key` for OpenAI, `x-api-key` for Anthropic) |
| `AZURE_FOUNDRY_RESOURCE` | Yes, when routing to Azure Foundry | Azure Foundry resource name (e.g. `your-foundry-resource`) |
| `AZURE_OPENAI_API_VERSION` | No | Azure OpenAI Responses API version (YYYY-MM-DD format). Default: `2025-04-01-preview`. |
| `AZURE_OPENAI_ENDPOINT` | No | Override Azure OpenAI base URL. Default: `https://{resource}.cognitiveservices.azure.com`. |
| `AZURE_ANTHROPIC_ENDPOINT` | No | Override Azure Anthropic base URL. Default: `https://{resource}.services.ai.azure.com`. |
| `AZURE_OPENAI_REASONING_EFFORT` | No | Force `reasoning.effort` for Azure OpenAI reasoning models: `none`, `minimal`, `low`, `medium`, `high`, `xhigh` (model support varies) |
| `AZURE_OPENAI_GENERAL_ALIAS_TARGET` | Required when clients use the alias | Real Azure OpenAI deployment that the public alias `cursorproxy/gpt-general` resolves to (e.g. `gpt-5.5-mini`). When unset and a client requests `gpt-general`, the proxy returns `503 azure_alias_unconfigured`. |
| `AZURE_OPENAI_GENERAL_REASONING_EFFORT` | No | Alias-only override of `reasoning.effort` for `cursorproxy/gpt-general`. Precedence: alias env > `AZURE_OPENAI_REASONING_EFFORT` > client value. Same allowed values as `AZURE_OPENAI_REASONING_EFFORT`. |
| `AZURE_ANTHROPIC_THINKING` | No | Default Claude thinking mode when request omits it: `adaptive` or `disabled` |
| `AZURE_ANTHROPIC_EFFORT` | No | Default Claude `output_config.effort` when request omits it: `low`, `medium`, `high`, or `max` |
| `REDIS_URL` | Docker: recommended | Local Redis URL e.g. `redis://redis:6379` — takes priority over Upstash |
| `KV_URL` | Vercel: **Yes** | Upstash Redis REST URL |
| `KV_TOKEN` | Vercel: **Yes** | Upstash Redis read-write token |
| `EDGEONE_KV_BINDING` | EdgeOne: no | KV namespace binding variable name in EdgeOne Pages edge functions. Default: `cursorproxy_kv`. |
| `UPSTREAM_DEEPSEEK` | No | Override DeepSeek upstream base URL. Default: `https://api.deepseek.com`. |
| `UPSTREAM_KIMI` | No | Override Kimi upstream base URL. Default: `https://api.moonshot.ai`. For current-code Azure Foundry Kimi, set `https://<resource>.services.ai.azure.com/openai` (without trailing `/v1/`) because the proxy appends `/v1/<path>` itself. |
| `UPSTREAM_MINIMAX` | No | Override MiniMax upstream base URL. Default: `https://api.minimax.io`. |
| `UPSTREAM_MIMO` | No | Override MiMo upstream base URL. Default: `https://api.xiaomimimo.com`. Token Plan: `https://token-plan-cn.xiaomimimo.com`. |
| `VISION_API_PROVIDER` | No | Vision backend: `minimax_vl` (uses `MINIMAX_API_KEY`) or `openai` (requires `VISION_API_KEY`). Default: `minimax_vl`. |
| `VISION_API_URL` | No | Override vision API endpoint. Default: `https://api.minimax.io/v1/coding_plan/vlm`. |
| `VISION_MODEL` | No | Vision model name. Default: `MiniMax-VL-01` (or `gpt-4o-mini` for OpenAI). |
| `VISION_API_KEY` | Only if `VISION_API_PROVIDER=openai` | OpenAI API key for vision (not needed for MiniMax VL-01) |
| `VISION_TIMEOUT_MS` | No | Per-image vision API call timeout (ms). Default: `15000`. On Vercel the function is killed at ~25 s if no initial response is sent, so a stuck vision call would block the whole request. Failed images become a placeholder; siblings still succeed. Set to `0` to disable (recommended only on Docker). |
| `VISION_CONCURRENCY` | No | Maximum parallel vision API calls per request. Default: `2`. Lower if the vision endpoint rate-limits on bursts; raise if your quota allows. |
| `DEBUG` | No | Set to `"true"` to enable verbose logs. Default: `false`. |
| `PORT` | No | HTTP port (Docker only). Default: `3000`. |
| `KV_TTL_SECONDS` | No | Default TTL (seconds) for cached reasoning + vision results. Default: `7200`. |
| `KV_RETRY_DELAYS_MS` | No | Comma-separated retry waits (ms) when fetching cached reasoning on the next turn. Total = sum. Default: `40,120,240,400`. Tune up if your KV has cold-start latency. |
| `UPSTREAM_CONNECT_TIMEOUT_MS` | No | Connect-phase fetch timeout (ms) for upstream providers. Default: `15000`. Cleared once headers arrive — does **not** abort streaming bodies. Set to `0` to disable. Applies on both Vercel and Docker. |
| `STREAM_TIMEOUT_SECONDS` | No | Wall-clock cap on a streaming response. Default: `280` (Vercel) / `0` (Docker). `0` disables. |
| `PRESTREAM_BUDGET_MS` | No | **Vercel only.** If reasoning-injection + vision conversion take longer than this, return a clean `504 prestream_timeout` instead of being killed by the platform at ~25 s. Default: `22000`. Ignored on Docker. |
| `SHUTDOWN_GRACE_MS` | No | Docker only. After `SIGTERM`/`SIGINT`, drain in-flight requests up to this many ms before forcing exit. Default: `25000`. |

> [!NOTE]
> **`UPSTREAM_*` and the `Host` header.** Each `UPSTREAM_<provider>` value is the upstream **base URL**. Before forwarding, the proxy sets `Host` to that URL’s hostname (then falls back to the static `host` in `PROVIDERS`, then the request URL). Example: `UPSTREAM_MIMO=https://token-plan-cn.xiaomimimo.com` sends `Host: token-plan-cn.xiaomimimo.com`, not `api.xiaomimimo.com`. Azure Foundry Kimi is the exception: `Host` comes from the fully resolved request URL.

> [!IMPORTANT]
> `VISION_API_KEY` is **only required when using OpenAI Vision**. If you use the default `minimax_vl` provider, the proxy automatically reuses your `MINIMAX_API_KEY` — no extra key needed.

> [!WARNING]
> If **none** of `REDIS_URL`, `KV_URL`+`KV_TOKEN`, or an EdgeOne Pages KV binding are set, the proxy still runs but **all KV-backed features are disabled**:
>
> - Multi-turn reasoning will fail on DeepSeek / Kimi / MiMo / split-reasoning MiniMax (provider returns 400 demanding `reasoning_content`).
> - Azure OpenAI `previous_response_id` chaining falls back to stateless mode (every turn resends the full conversation; reasoning-token costs go up substantially).
> - Claude adaptive thinking is regenerated from scratch every turn.
> - Vision descriptions are recomputed on every paste of the same screenshot.
>
> Configure at least one KV backend for any production-like usage.

---

## Generating `CURSORPROXY_API_KEY`

Use any long random string (treat it like a password). On Linux or macOS with OpenSSL:

```bash
openssl rand -hex 32
```

Copy the output into your deployment env and into Cursor (no spaces or newlines). Alternative:

```bash
openssl rand -base64 32 | tr -d '\n'
```

---

## Routing

For the unified base URL `https://<host>/v1`, the upstream provider is chosen from the JSON `model` field by bare name pattern (`deepseek…`, `kimi…`, `minimax…` / `MiniMax…`, `mimo…`, `claude…`, `gpt-…`, case-insensitive). A `cursorproxy/` prefix (or legacy `azure/`) is automatically stripped before forwarding. Requests without a model default to **DeepSeek** unless you append `?provider=kimi`, `?provider=minimax`, `?provider=mimo`, `?provider=azureopenai`, or `?provider=azureanthropic`.

`claude*` models (e.g. `claude-sonnet-4-6`) route to the **Azure Anthropic** endpoint. `gpt-*` and `o*` models (e.g. `gpt-5.5`, `o4-mini`) route to the **Azure OpenAI** endpoint. The `cursorproxy/` prefix is stripped before forwarding — Azure expects only the bare deployment name. For backward compatibility, legacy `azure/` prefixed IDs are also accepted.

`GET /v1/models` is handled locally by the proxy and returns an OpenAI-compatible model list from `CURSORPROXY_MODELS`. If `CURSORPROXY_MODELS` is unset or empty, the endpoint returns an empty list. The endpoint follows the same `CURSORPROXY_API_KEY` authentication as chat requests.

Example:

```bash
CURSORPROXY_MODELS=deepseek-v4-pro,kimi-k2.6,MiniMax-M3,mimo-v2.5-pro,claude-sonnet-4-6,gpt-5.5,gpt-general
```

### Azure Foundry Kimi endpoint reminder

Azure Foundry's official Kimi sample shows the OpenAI-compatible base URL as
`https://<resource>.services.ai.azure.com/openai/v1/`. With the current generic
Kimi provider code, `UPSTREAM_KIMI` is treated as the base before the proxy adds
`/v1/chat/completions`, so configure it without the final `/v1/`:

```env
UPSTREAM_KIMI=https://<resource>.services.ai.azure.com/openai
KIMI_API_KEY=<your-azure-foundry-key>
CURSORPROXY_MODELS=Kimi-K2.6
```

Do **not** set `UPSTREAM_KIMI` to the full official `/openai/v1/` base unless the
proxy URL builder is changed; otherwise the upstream URL becomes
`/openai/v1/v1/chat/completions` (or `/openai/v1//v1/chat/completions`) and Azure
returns `404 Resource not found`. Use the exact Azure deployment name/case, such
as `Kimi-K2.6`.

This URL setting avoids the duplicated `/v1` path. The proxy also isolates
outgoing headers for Azure Foundry Kimi, so EdgeOne/CDN/Cookie headers are not
forwarded upstream and the `Host` header is the Azure hostname. If you still see
HTTP `431`, redeploy the header-isolation fix and verify `UPSTREAM_REQUEST_DUMP`
shows only the minimal upstream headers.

### Azure OpenAI alias `cursorproxy/gpt-general`

`cursorproxy/gpt-general` is a fixed public alias that resolves to a real Azure OpenAI deployment chosen at runtime via `AZURE_OPENAI_GENERAL_ALIAS_TARGET`. Operators can retarget the alias (e.g. `gpt-5.5` → `gpt-5.5-mini`) with a single env-var change instead of asking every Cursor user to update their model setting.

How it works:

1. The client sends `model: "cursorproxy/gpt-general"` (or bare `gpt-general`).
2. The proxy resolves the alias to whatever `AZURE_OPENAI_GENERAL_ALIAS_TARGET` points at, rewrites `parsedBody.model` to the resolved deployment, and forwards to Azure.
3. Every response chunk's `model` field is rewritten back to `cursorproxy/gpt-general` so the client sees the alias it asked for. The resolved deployment name never leaks back.

`AZURE_OPENAI_GENERAL_REASONING_EFFORT`, when set, applies **only** to alias requests. Precedence (highest first), all gated on the resolved deployment being a reasoning model (`gpt-5.x`, `o<digit>`):

1. `AZURE_OPENAI_GENERAL_REASONING_EFFORT` — alias-specific.
2. `AZURE_OPENAI_REASONING_EFFORT` — global Azure OpenAI knob.
3. Whatever the client sent.

Add `gpt-general` to `CURSORPROXY_MODELS` to expose it via `GET /v1/models`. `CURSORPROXY_MODELS` is **discovery-only** — not an allowlist for routing, so the alias works as long as `AZURE_OPENAI_GENERAL_ALIAS_TARGET` is set, even if it's omitted from `CURSORPROXY_MODELS`.

Diagnostics for verifying the alias path:

```text
[cursorProxy:proxy] AZURE_ALIAS_RESOLVED  alias: gpt-general  target: <deployment>
[cursorProxy:azure-openai] REASONING_EFFORT  effort: <value>  source: alias  alias: gpt-general
```

`source: alias` confirms the alias env won the precedence ladder. If you see `source: global` or `source: client`, the alias env was unset or set to a value outside the allowed list.

> [!NOTE]
> Cursor decides which tools to attach (e.g. `apply_patch`, `edit_file`) based on the **client-facing** model id, not the resolved deployment. The generic `gpt-general` id **does not** unlock Cursor's `apply_patch` tool because `gpt-general` does not match Cursor's internal `gpt-5.x` / `o-series` pattern. The same pattern check also controls Cursor's BYOK vision validation, creating an inverse trade-off:
>
> | Model id | `apply_patch` tool | Vision / images |
> |---|---|---|
> | `gpt-general` (alias) | ❌ Not sent — alias skips pattern | ✅ Works — alias skips BYOK validation |
> | `gpt-5.4` (named directly) | ✅ Sent — name matches pattern | ❌ Broken — name triggers BYOK validation → 401 |
>
> For `apply_patch`-heavy workflows, use `cursorproxy/gpt-5.4` instead of the alias. Note that `gpt-5.5` named directly no longer routes through custom base URLs (intercepted by Cursor since ~May 2025) — use `gpt-5.4`. See [[Known-Issues]] for full details on both limitations.

## Configure Cursor (or any OpenAI-compatible client)

Use **one** OpenAI-compatible base URL. Cursor sends **`CURSORPROXY_API_KEY`** (never the upstream provider keys). The proxy picks the upstream from the **model** name and adds the correct provider `Authorization` header server-side.

| Mode | Base URL | How provider is chosen |
|---|---|---|
| **Unified (recommended)** | `https://<your-host>/v1` | From `model`: `deepseek*`, `kimi*`, `minimax*` / `MiniMax*`, `mimo*`, `claude*`, `gpt-*`, `o*` |
| **Legacy path override** | `https://<your-host>/deepseek/v1`, `/kimi/v1`, `/minimax/v1`, `/mimo/v1`, `/azure-openai/v1`, `/azure-anthropic/v1` | Upstream provider is fixed by the path segment only. **Authentication is unchanged:** if `CURSORPROXY_API_KEY` is set, Cursor must still send it on every request (legacy URLs do **not** skip the proxy key). |

When `CURSORPROXY_API_KEY` is unset (local dev only), no client secret is required for any path, unified or legacy.

### Example models (unified URL)

| Provider | Example `model` values |
|---|---|
| DeepSeek | **`deepseek-v4-pro`**, **`deepseek-v4-flash`** ([official V4 IDs](https://api-docs.deepseek.com/news/news260424)) |
| Kimi | `kimi-k2.6`, `kimi-k2-thinking` |
| MiniMax | `MiniMax-M3`, `MiniMax-M2.7`, `MiniMax-M2.5` |
| MiMo (Xiaomi) | `mimo-v2.5-pro`, `mimo-v2.5`, `mimo-v2-flash`, `mimo-v2-omni` ([model list](https://platform.xiaomimimo.com/docs/en-US/quick-start/model)) |
| Azure Foundry (OpenAI) | `gpt-5.5`, `gpt-5.3-codex`, `o4-mini` (any `gpt-*` or `o*` model), or the alias `gpt-general` |
|| Azure Foundry (Claude) | `claude-sonnet-4-6`, `claude-opus-4-7`, `claude-haiku-4-5` |

> [!IMPORTANT]
> **Model IDs are case-sensitive for MiniMax and Azure Foundry.** Use exact casing: `MiniMax-M3` (not `minimax-m3`), `Kimi-K2.6` (not `kimi-k2.6`), `gpt-5.5` (not `GPT-5.5`). The proxy forwards model names exactly as provided to upstream APIs.

In Cursor → **Settings → Models → Add Custom Model**:

| Field | Value |
|---|---|
| Base URL | `https://<your-host>/v1` |
| API Key | Your **`CURSORPROXY_API_KEY`** value |
| Model | e.g. **`deepseek-v4-pro`** or `mimo-v2.5-pro` |

**Auth:** Send the proxy secret as `Authorization: Bearer <CURSORPROXY_API_KEY>` (Cursor's default) or as the `x-api-key` header.

### MiniMax behavior

- **Model ID casing:** MiniMax model IDs are **case-sensitive**. Use `MiniMax-M3`, `MiniMax-M2.7`, `MiniMax-M2.5` — not lowercase variants. The proxy forwards the model name verbatim; lowercase will be rejected by the MiniMax API.
- **MiniMax M3 (native multimodal):** M3 accepts `image_url` and `video_url` content natively with a 1M-token context window. The vision bridge is automatically bypassed for any model whose name starts with `minimax-m3` (case-insensitive match on the bare name). `thinking: { type: "adaptive" }` is injected when the client omits it, enabling the model's interleaved reasoning mode. Explicit `thinking: { type: "disabled" }` from the client is preserved.
- **MiniMax M2.x (text-only):** M2.7, M2.5, M2.1, and M2 use the vision bridge (images converted to text via MiniMax VL-01 by default) and only support `reasoning_split: true` for reasoning separation.
- **Reasoning field:** All MiniMax models use `reasoning_details` (object/array, full replacement per delta) — cached via the reasoning bridge for multi-turn reuse, same pattern as DeepSeek/Kimi `reasoning_content`.
- **Upstream docs:** [Chat Completions API (OpenAI-compatible)](https://platform.minimax.io/docs/api-reference/text-chat-openai)

### MiMo (Xiaomi) behavior

- **Standard API vs Token Plan:** Both use the same provider (`mimo`), the same env var **`MIMO_API_KEY`** (sent upstream as `Authorization: Bearer …`), and the same OpenAI-compatible `/v1/chat/completions` path. The only difference is the upstream **base URL**:
  - **Standard (default):** leave `UPSTREAM_MIMO` unset → `https://api.xiaomimimo.com`.
  - **Token Plan:** set `UPSTREAM_MIMO=https://token-plan-cn.xiaomimimo.com` (use the key Xiaomi issued for that product).
  - One deployment picks **one** base URL. To serve both endpoints at once, run two proxy instances with different `.env` files.
- **Thinking:** The proxy injects `thinking: { type: "enabled" }` on every MiMo request so `reasoning_content` is returned and cached for multi-turn reuse (same pattern as DeepSeek).
- **Vision:** `mimo-v2.5` and `mimo-v2-omni` accept `image_url` / audio / video natively — images are forwarded as-is. Text-only models (`mimo-v2.5-pro`, `mimo-v2-pro`, `mimo-v2-flash`, TTS variants) use the vision bridge via `requiresVisionBridge()` (images converted to text via MiniMax VL-01 by default). See `doc/vision-bridge.md` in the repo for the full routing diagram.
- **Host header:** With any `UPSTREAM_MIMO` override, the proxy sets upstream `Host` to that URL’s hostname (see the `UPSTREAM_*` note above). Required for Token Plan; default standard API uses `api.xiaomimimo.com` automatically.
- **Multi-turn logs:** On follow-up turns with cached reasoning, production logs include `[cursorProxy:proxy] INJECT_SUMMARY turns: … hits: …` (always-on). `INJECT_RECOVERED` appears only when a KV miss was recovered after retry (`recovered: 1`), not on a normal immediate hit. Per-index detail stays under `[cursorProxy:reasoning]` when `DEBUG=true`.
- **Upstream docs:** [OpenAI-compatible API](https://platform.xiaomimimo.com/docs/en-US/api/chat/openai-api)

---

## Azure OpenAI Content Filter Diagnostics

If an Azure OpenAI request returns HTTP 200 but ends with no useful content, the Azure AI Foundry content filter likely terminated the response. The proxy logs this as:

```text
AZURE_RESPONSE_INCOMPLETE status: incomplete error: (none) incomplete: content_filter
AZURE_STREAM_SUMMARY reason: response.incomplete content: 49 refusal: 0
```

This is an Azure decision, not a proxy routing, auth, JSON-shape, or tool-schema bug.

> [!NOTE]
> The proxy does not cache incomplete Azure OpenAI response IDs, so a content-filter-blocked response is never reused through `previous_response_id` on a later turn.

If you hit this, try a relaxed custom Azure AI Foundry content filter attached to your specific deployment, use the least-blocking harm-category settings your tenant allows, and — if permitted — set Prompt Shields to annotate-only. Tenant-baseline policies can still override deployment-level settings.
