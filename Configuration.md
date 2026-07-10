# Configuration

## Quick Start

```env
# Proxy auth (generate with: openssl rand -hex 32)
CURSORPROXY_API_KEY=sk-your-proxy-secret

# Provider API keys: set only the providers you use
DEEPSEEK_API_KEY=sk-xxxxxxxx
KIMI_API_KEY=sk-xxxxxxxx
MINIMAX_API_KEY=sk-xxxxxxxx
MIMO_API_KEY=sk-xxxxxxxx
GLM_API_KEY=sk-xxxxxxxx

# Expose models via GET /v1/models
CURSORPROXY_MODELS=MiniMax-M3,deepseek-v4-pro,kimi-k2.7-code,mimo-v2.5-pro,GLM-5.2

# Optional: global Z.AI Coding Plan endpoint
# UPSTREAM_GLM=https://api.z.ai/api/coding/paas/v4
```

> [!IMPORTANT]
> **Model IDs are case-sensitive for MiniMax and Azure Foundry.** Use exact casing: `MiniMax-M3` (not `minimax-m3`), `Kimi-K2.6` (not `kimi-k2.6`), `gpt-5.5` (not `GPT-5.5`). GLM model IDs are accepted case-insensitively and forwarded to ZHIPU/Z.AI as lowercase.

---

## Generating `CURSORPROXY_API_KEY`

```bash
openssl rand -hex 32
```

Alternative:

```bash
openssl rand -base64 32 | tr -d '\n'
```

Copy the output into your deployment env and into Cursor (no spaces or newlines).

---

## Routing

The upstream provider is chosen from the `model` field in each request:

| Model prefix | Provider | Endpoint |
|---|---|---|
| `deepseek*` | DeepSeek | `https://api.deepseek.com` |
| `kimi*` | Kimi | `https://api.moonshot.ai` |
| `minimax*` / `MiniMax*` | MiniMax | `https://api.minimax.io` |
| `mimo*` | MiMo (Xiaomi) | `https://api.xiaomimimo.com` |
| `glm*` / `GLM*` | GLM (ZHIPU AI / Z.AI) | `https://open.bigmodel.cn/api/coding/paas/v4` |
| `claude*` | Azure Anthropic | See [Azure](Azure) |
| `gpt-*` / `o*` | Azure OpenAI | See [Azure](Azure) |

A `cursorproxy/` prefix (or legacy `azure/`) is automatically stripped before forwarding. The `GET /v1/models` endpoint returns models from `CURSORPROXY_MODELS` as `cursorproxy/<id>`.

> [!NOTE]
> The `openaicompat` provider (reached via the `/openaicompat/v1/` route or the `compatible-*` model aliases such as `compatible-gpt-5.6`) defaults to **Chat Completions** passthrough. Set `OPENAICOMPAT_CHAT_CACHE_MODE=facade` with `OPENAICOMPAT_WIRE_API=chat` to normalize raw Chat cache-hit usage, or `OPENAICOMPAT_CHAT_CACHE_MODE=remote` to also send a stable `prompt_cache_key` for upstream-owned state/cache mapping. Set `OPENAICOMPAT_WIRE_API=responses` with `OPENAICOMPAT_CACHE_HIT_MODE=sub2api` to route to upstream `/v1/responses` and enable codex-style `previous_response_id` chaining via KV. Both cache env vars may be configured together; `OPENAICOMPAT_WIRE_API` selects the active branch. See [Compatible Providers](Compatible-Providers) for setup and mode selection.

### Cursor Setup

In Cursor → **Settings → Models → Add Custom Model**:

| Field | Value |
|---|---|
| Base URL | `https://<your-host>/v1` |
| API Key | Your `CURSORPROXY_API_KEY` value |
| Model | Choose from `/v1/models` or enter manually |

**Auth:** Cursor sends the proxy secret as `Authorization: Bearer <key>` (default) or `x-api-key`. The proxy adds the correct upstream auth header server-side — Cursor never sees your provider keys.

### Model Discovery

```
GET /v1/models
Authorization: Bearer <CURSORPROXY_API_KEY>
```

Returns configured models with `cursorproxy/` prefix:

```json
{"data": [{"id": "cursorproxy/MiniMax-M3"}, {"id": "cursorproxy/deepseek-v4-pro"}, ...]}
```

### Example Models

| Provider | Model IDs |
|---|---|
| DeepSeek | `deepseek-v4-pro`, `deepseek-v4-flash` |
| Kimi | `kimi-k2.7-code` (coding), `kimi-k2.6`, `kimi-k2.5` |
| MiniMax | `MiniMax-M3`, `MiniMax-M2.7`, `MiniMax-M2.5` |
| MiMo | `mimo-v2.5-pro`, `mimo-v2.5`, `mimo-v2-flash`, `mimo-v2-omni` |
| GLM | `GLM-5.2`, `glm-5.2`, `glm-5.2[1m]` |
| Azure OpenAI | `gpt-5.5`, `gpt-5.3-codex`, `o4-mini`, `gpt-general` (alias) |
| Azure Anthropic | `claude-sonnet-4-6`, `claude-opus-4-7`, `claude-haiku-4-5` |

---

## See Also

- [Environment Variables](Environment-Variables) — Full env var reference with defaults
- [Provider Behavior](Provider-Behavior) — DeepSeek, Kimi, MiniMax, MiMo, GLM, and compatible-provider behavior details
- [Azure](Azure) — Azure Foundry alias, Kimi endpoint, and content filter
- [Deployment](Deployment) — Platform-specific deployment guides
