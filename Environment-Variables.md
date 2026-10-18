# Environment Variables

User-facing reference of environment variables grouped by category.

---

## Authentication & Models

| Variable | Required | Description |
|---|---|---|
| `CURSORPROXY_API_KEY` | **Recommended** | Client auth secret (`Authorization: Bearer ...` or `x-api-key`). If unset, the proxy does not authenticate clients (local dev only). |
| `CURSORPROXY_MODELS` | No | Comma- or newline-separated bare model IDs for `GET /v1/models` discovery. Duplicates are removed. Example: `MiniMax-M3,deepseek-flash,kimi-k3,mimo-v2.6-pro,glm-5.3`. TokenRouter family prefixes (client ID forwarded as-is, including `-free`): `moonshotai/kimi-k3,deepseek/deepseek-v4-pro-0813,deepseek/deepseek-v4-flash-0731,qwen/qwen3.8-max,z-ai/glm-5.2,z-ai/glm-5.3` |

---

## Provider API Keys

| Variable | Required | Description |
|---|---|---|
| `DEEPSEEK_API_KEY` | For DeepSeek | Upstream DeepSeek API key |
| `DEEPSEEK_REASONING_EFFORT` | No | Thinking effort: `low`, `high` (default), or `max` |
| `KIMI_API_KEY` | For Kimi | Upstream Kimi API key. For Azure Foundry Kimi, set this to the Azure Foundry key |
| `MINIMAX_API_KEY` | For MiniMax | Upstream MiniMax API key (also reused for the default `minimax_vl` vision backend) |
| `MIMO_API_KEY` | For MiMo | Upstream Xiaomi MiMo API key |
| `GLM_API_KEY` | For GLM | Upstream ZHIPU AI / Z.AI API key |
| `FIREWORKS_API_KEY` | For Fireworks AI | Upstream Fireworks API key |
| `TOKENROUTER_API_KEY` | For TokenRouter | Upstream PaleBlueDot TokenRouter API key |
| `GLM_REASONING_EFFORT` | No | Native GLM-5.3/Flash/FlashX standard API: `low`, `high`, `max` (default). Coding Plan (GLM-5.3/Flash) also accepts `none`, `minimal`, `medium`, `xhigh` and maps them upstream to low/high/max; thinking stays on. Invalid explicit settings for the endpoint return 400. GLM-5.2 and gateways retain their broader effort support. Pre-5.2 models strip effort. Env overrides client. See [effort mappings](Provider-Behavior#glm-zhipu-ai--zai). |
| `FIREWORKS_GLM_REASONING_EFFORT` | No | Fireworks-hosted GLM 5.2 reasoning effort. Effective levels are `max` (default, deep reasoning) and `high` (enhanced reasoning); `xhigh`/`low`/`medium` are accepted but collapsed upstream, and `none` disables thinking. Independent of `GLM_REASONING_EFFORT`. Overrides any client-sent value. |

---

## Compatible Providers

| Variable | Required | Description |
|---|---|---|
| `OPENAICOMPAT_API_KEY` | For OpenAI-compatible | API key sent as `Authorization: Bearer` |
| `UPSTREAM_OPENAICOMPAT` | No | Base URL. Default: `https://api.openai.com` |
| `OPENAICOMPAT_DEFAULT_MODEL` | No | Default model when client omits it (e.g. `gpt-6.1-sol` for the `compatible-gpt-6.1-sol` alias target) |
| `OPENAICOMPAT_REASONING_CACHE` | No | `true` to enable reasoning bridge caching (default: off). Chat Completions mode only — ignored when `OPENAICOMPAT_WIRE_API=responses` |
| `OPENAICOMPAT_WIRE_API` | No | `chat` (default) or `responses`. Selects the upstream wire format. `responses` routes `/v1/chat/completions` to upstream `/v1/responses` and enables `previous_response_id` state chaining via KV. Requires a KV backend. Invalid values fall back to `chat`. See [Compatible Providers — Responses API Mode](https://github.com/lqdflying/cursorProxy/wiki/Compatible-Providers#responses-api-mode) |
| `OPENAICOMPAT_CHAT_CACHE_MODE` | No | `passthrough` (default), `facade`, or `remote`. Chat Completions mode only — `facade` normalizes raw Chat cache-hit usage into `usage.prompt_tokens_details.cached_tokens`; `remote` also injects/preserves a stable `prompt_cache_key` and forwards `Session_id` for upstream-owned state/cache mapping. Ignored when `OPENAICOMPAT_WIRE_API=responses`. |
| `OPENAICOMPAT_CACHE_HIT_MODE` | No | `default`, `sub2api`, `halo`, or `passion8`. Responses mode only. `sub2api` adds GPT-5/Codex cache hints and session-scoped fallback handling. `halo` and `passion8` share `halo_*` prompt-key derivation, `Session_id`, Halo diagnostics/KV scope, and stateless-first tool-output behavior. Use `halo` when extra Cursor MCP tool-call compatibility handling is needed; use `passion8` when the gateway works better with upstream tool schemas left unchanged. Invalid values return 400 in Responses mode. Ignored in Chat mode. |
| `OPENAICOMPAT_REASONING_EFFORT` | No | OpenAI-compatible Chat and Responses modes. Allowed values: `none`, `minimal`, `low`, `medium`, `high`, `xhigh`, `max`. Overrides client-sent effort. Chat mode forwards flat `reasoning_effort`; Responses mode forwards nested `reasoning.effort`. For GPT-5.6 Sol, `max` is the highest single-model effort; GPT-5.5 requests fall back to `xhigh` because GPT-5.5 does not support `max`. `ultra` is multi-agent orchestration, not an allowed effort value. Model/upstream support varies and unsupported values may be rejected. Invalid values, including `ultra`, are ignored with a one-time `OPENAICOMPAT_REASONING_EFFORT_INVALID` log. See [Compatible Providers](Compatible-Providers#gpt-56-sol-capabilities). |
| `ANTHROPICCOMPAT_API_KEY` | For Anthropic-compatible | API key |
| `UPSTREAM_ANTHROPICCOMPAT` | No | Base URL. Default: `https://api.anthropic.com` |
| `ANTHROPICCOMPAT_AUTH_MODE` | No | `api-key` (default, sends `x-api-key`) or `bearer` (sends `Authorization: Bearer`) |
| `ANTHROPICCOMPAT_DEFAULT_MODEL` | No | Default model when client omits it (e.g. `claude-sonnet-5-5`) |
| `ANTHROPICCOMPAT_THINKING_CACHE` | No | `true` to enable Claude thinking block caching (default: off) |

See [Compatible Providers](Compatible-Providers) for detailed usage.

---

## Upstream Base URLs

| Variable | Default | Description |
|---|---|---|
| `UPSTREAM_DEEPSEEK` | `https://api.deepseek.com` | Override DeepSeek base URL |
| `UPSTREAM_KIMI` | `https://api.moonshot.ai` | Override Kimi base URL. For Azure Foundry Kimi, set without trailing `/v1/` |
| `UPSTREAM_MINIMAX` | `https://api.minimax.io` | Override MiniMax base URL |
| `UPSTREAM_MIMO` | `https://api.xiaomimimo.com` | Override MiMo base URL. Token Plan: `https://token-plan-cn.xiaomimimo.com` |
| `UPSTREAM_GLM` | `https://open.bigmodel.cn/api/coding/paas/v4` | Override GLM Coding Plan base URL. Set `https://api.z.ai/api/coding/paas/v4` for the global Z.AI endpoint |
| `UPSTREAM_FIREWORKS` | `https://api.fireworks.ai/inference` | Override Fireworks AI base URL |
| `UPSTREAM_TOKENROUTER` | `https://api.tokenrouter.com/v1` | Override TokenRouter base URL. Accepts the value with or without a trailing `/v1` |

> [!NOTE]
> Each `UPSTREAM_*` value is the upstream **base URL**. Before forwarding, the proxy sets `Host` to that URL's hostname. Azure Foundry Kimi is the exception: `Host` comes from the fully resolved request URL. GLM uses the Coding Plan base without a `/v1` segment; the proxy appends `/chat/completions` directly.

---

## Azure Foundry

| Variable | Required | Description |
|---|---|---|
| `AZURE_FOUNDRY_API_KEY` | For Azure Foundry | Upstream API key (used as `api-key` for OpenAI, `x-api-key` for Anthropic) |
| `AZURE_FOUNDRY_RESOURCE` | For Azure Foundry | Resource name (e.g. `your-foundry-resource`) |
| `AZURE_OPENAI_API_VERSION` | No | Responses API version. Default: `2025-04-01-preview` |
| `AZURE_OPENAI_ENDPOINT` | No | Override full OpenAI base URL |
| `AZURE_ANTHROPIC_ENDPOINT` | No | Override full Anthropic base URL |
| `AZURE_OPENAI_REASONING_EFFORT` | No | Force reasoning effort for Azure OpenAI reasoning models: `none`, `minimal`, `low`, `medium`, `high`, `xhigh`; `max` for GPT-6/GPT-5.6 |
| `AZURE_OPENAI_GENERAL_ALIAS_TARGET` | For alias | Real Azure OpenAI deployment for `cursorproxy/gpt-general` (e.g. `gpt-6.1-sol`, using your actual deployment name). Returns `503 azure_alias_unconfigured` if unset. |
| `AZURE_OPENAI_GENERAL_REASONING_EFFORT` | No | Alias-only override of reasoning effort. Precedence: alias > `AZURE_OPENAI_REASONING_EFFORT` > client value. |
| `AZURE_ANTHROPIC_THINKING` | No | Default Claude thinking mode. New models: `adaptive`; Sonnet 5.5 also supports `between_tools` at low/medium/high; only Haiku 5.5 supports `disabled`, at low/medium/high |
| `AZURE_ANTHROPIC_EFFORT` | No | Default Claude effort: `low`, `medium`, `high`, `max`; new Claude models also accept `xhigh` |

See [Azure](Azure) for detailed Azure configuration.

---

## KV Storage

| Variable | Required | Description |
|---|---|---|
| `REDIS_URL` | Docker: recommended | Local Redis URL e.g. `redis://redis:6379` |
| `KV_URL` | Vercel: **Yes** | Upstash Redis REST URL |
| `KV_TOKEN` | Vercel: **Yes** | Upstash Redis read-write token |
| `EDGEONE_KV_BINDING` | EdgeOne: no | KV binding name. Default: `cursorproxy_kv` |
| `KV_TTL_SECONDS` | No | Cache TTL for conversation-scoped entries. Default: `7200` (2h) |
| `KV_IMAGE_TTL_SECONDS` | No | TTL for image-description cache (`img:*` keys). Default: `604800` (7d) |
| `KV_RETRY_DELAYS_MS` | No | Reasoning lookup retry delays in ms. Default: `40,120,240,400` |
| `KV_FETCH_TIMEOUT_MS` | No | Upstash REST timeout in ms. Default: `8000`. `0` = disabled |

> [!WARNING]
> If **none** of `REDIS_URL`, `KV_URL`+`KV_TOKEN`, or an EdgeOne Pages KV binding are set, the proxy still runs but **all KV-backed features are disabled**:
>
> - Multi-turn reasoning quality degrades on DeepSeek / Kimi / MiMo / MiniMax / GLM / TokenRouter. Kimi K3 and TokenRouter K3 specifically require complete prior assistant reasoning, so follow-up turns and tool loops can fail when cached reasoning is unavailable.
> - Azure OpenAI and OpenAI-compatible Responses-mode `previous_response_id` chaining falls back to stateless mode
> - Claude adaptive thinking regenerated from scratch every turn
> - Vision descriptions recomputed on every paste

---

## Vision Bridge

| Variable | Required | Description |
|---|---|---|
| `VISION_API_PROVIDER` | No | `minimax_vl` (default, uses `MINIMAX_API_KEY`) or `openai` (requires `VISION_API_KEY`) |
| `VISION_API_URL` | No | Override vision endpoint. Default: `https://api.minimax.io/v1/coding_plan/vlm` |
| `VISION_MODEL` | No | Vision model. Default: `MiniMax-VL-01` for minimax_vl; `gpt-6-luna` for openai |
| `VISION_API_KEY` | For OpenAI vision | OpenAI API key (not needed for `minimax_vl`) |
| `VISION_TIMEOUT_MS` | No | Per-image timeout in ms. Default: `15000`. `0` = disabled |
| `VISION_CONCURRENCY` | No | Max parallel vision calls per request. Default: `2` |

> [!IMPORTANT]
> `VISION_API_KEY` is only required when using OpenAI Vision. The default `minimax_vl` provider reuses `MINIMAX_API_KEY`.

---

## Tuning

| Variable | Default | Description |
|---|---|---|
| `UPSTREAM_CONNECT_TIMEOUT_MS` | `15000` | Connect-phase timeout. Cleared once upstream headers arrive, so it does not limit an active streaming body. `0` = disabled. |
| `STREAM_TIMEOUT_SECONDS` | `280` (Vercel) / `110` (EdgeOne) / `0` (Docker) | Total stream wall-clock cap after headers. It is not an idle timeout; long gaps between SSE events are allowed until the total cap expires. Docker streams are unbounded unless you set this explicitly. |
| `PRESTREAM_BUDGET_MS` | `22000` | **Vercel only.** Pre-stream timeout before first byte. |
| `SHUTDOWN_GRACE_MS` | `25000` | **Docker only.** In-flight request drain after SIGTERM |
| `ACC_CONTENT_CAP_CHARS` | `4000000` | Per-stream content accumulator cap |
| `ACC_REASONING_CAP_CHARS` | `8000000` | Per-stream reasoning accumulator cap |

> [!NOTE]
> For streaming requests, `RES 200` records the accepted HTTP response status after upstream headers arrive. It does not prove the SSE stream completed. In OpenAI-compatible Responses mode, use `OAI_STREAM_LIFECYCLE terminal: completed` to confirm success; `failed`, `incomplete`, `timeout`, `read_error`, `pipeline_error`, `unexpected_eof`, and `cancelled` are abnormal terminal outcomes.

---

## Debug & Platform

| Variable | Default | Description |
|---|---|---|
| `DEBUG` | `false` | Set to `"true"` for verbose proxy and server logs |
| `PORT` | `3000` | HTTP port (Docker only) |
