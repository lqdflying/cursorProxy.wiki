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

# Optional: PaleBlueDot TokenRouter (family prefixes; client ID forwarded as-is)
# TOKENROUTER_API_KEY=sk-xxxxxxxx
# Add to CURSORPROXY_MODELS: moonshotai/kimi-k3,deepseek/deepseek-v4-pro-0813,deepseek/deepseek-v4-flash-0731,qwen/qwen3.8-max,z-ai/glm-5.2,z-ai/glm-5.3

# Expose models via GET /v1/models
CURSORPROXY_MODELS=MiniMax-M3,deepseek-flash,kimi-k3,mimo-v2.6-pro,glm-5.3

# Optional: global Z.AI Coding Plan endpoint
# UPSTREAM_GLM=https://api.z.ai/api/coding/paas/v4
```

> [!IMPORTANT]
> **Model IDs are case-sensitive for MiniMax and Azure Foundry.** Use exact casing: `MiniMax-M3` (not `minimax-m3`), `Kimi-K2.6` (not `kimi-k2.6`), `gpt-5.5` (not `GPT-5.5`). Native Moonshot K3 uses the exact ID `kimi-k3`. GLM model IDs are accepted case-insensitively and forwarded to ZHIPU/Z.AI as lowercase.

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
| Family prefixes `moonshotai/kimi-k3*`, `deepseek/deepseek-v4-pro*`, `deepseek/deepseek-v4-flash*`, `qwen/qwen3.8-max*`, `z-ai/glm-5.2*`, `z-ai/glm-5.3*`, or `tokenrouter/` prefix | TokenRouter | `https://api.tokenrouter.com/v1` |
| `deepseek*` | DeepSeek | `https://api.deepseek.com` |
| `kimi*` | Kimi | `https://api.moonshot.ai` |
| `minimax*` / `MiniMax*` | MiniMax | `https://api.minimax.io` |
| `mimo*` | MiMo (Xiaomi) | `https://api.xiaomimimo.com` |
| `glm*` / `GLM*` | GLM (ZHIPU AI / Z.AI) | `https://open.bigmodel.cn/api/coding/paas/v4` |
| `claude*` | Azure Anthropic | See [Azure](Azure) |
| `gpt-*` / `o*` | Azure OpenAI | See [Azure](Azure) |

A `cursorproxy/` prefix (or legacy `azure/`) is automatically stripped before forwarding. The `GET /v1/models` endpoint returns models from `CURSORPROXY_MODELS` as `cursorproxy/<id>`.

> [!IMPORTANT]
> TokenRouter family prefixes are matched **before** native `kimi*`, `deepseek*`, and `glm*` rules. Use `cursorproxy/moonshotai/kimi-k3` for TokenRouter K3 and `cursorproxy/kimi-k3` for native Moonshot; use `cursorproxy/z-ai/glm-5.2` for TokenRouter GLM 5.2 and `cursorproxy/glm-5.2` for native GLM. The client catalog ID (including `-free`) is forwarded unchanged. Unknown stems on the `/tokenrouter/v1` route return `400 tokenrouter_model_unsupported`; if TokenRouter itself rejects an allowlisted ID such as `z-ai/glm-5.3`, that upstream 400 is returned as-is.

> [!NOTE]
> The `openaicompat` provider (reached via the `/openaicompat/v1/` route or the `compatible-*` model aliases such as `compatible-gpt-5.6`) defaults to **Chat Completions** passthrough. Chat mode supports `passthrough|facade|remote`. Responses mode supports `OPENAICOMPAT_CACHE_HIT_MODE=default|sub2api|halo|passion8`. `OPENAICOMPAT_WIRE_API` selects the active branch. Probe the upstream before choosing a non-default mode; see [Compatible Providers](Compatible-Providers).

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
{"data": [{"id": "cursorproxy/MiniMax-M3"}, {"id": "cursorproxy/deepseek-flash"}, ...]}
```

### Example Models

| Provider | Model IDs |
|---|---|
| DeepSeek | `deepseek-flash` (default, V4.1 Flash), `deepseek-v4-pro` |
| Kimi | `kimi-k3` (default), `kimi-k2.7-code`, `kimi-k2.7-code-highspeed`, `kimi-k2.6` |
| MiniMax | `MiniMax-M3` (default), `MiniMax-M3.1-Flash-Preview` (opt-in access), `MiniMax-M2.7`, `MiniMax-M2.7-highspeed` |
| MiMo | `mimo-v2.6-pro` (default), `mimo-v2.6-flash`, `mimo-v2.6-pro-ultraspeed` |
| GLM | `glm-5.3` (default), `glm-5.3-flash`, `glm-5.3-flashx` (standard API only) |
| TokenRouter | `moonshotai/kimi-k3*`, `deepseek/deepseek-v4-pro*`, `deepseek/deepseek-v4-flash*`, `qwen/qwen3.8-max*`, `z-ai/glm-5.2*`, `z-ai/glm-5.3*` |
| Azure OpenAI | Your deployments of `gpt-6.1-sol`, `gpt-6-astra`, `gpt-6-luna`; `gpt-general` (configured alias) |
| Azure Anthropic | `claude-sonnet-5-5` (default), `claude-opus-5-5`, `claude-haiku-5-5`, `claude-fable-5-1` |
| Fireworks | `fireworks/deepseek-v4p1-flash`, `fireworks/kimi-k3`, `fireworks/glm-5p3`, `fireworks/glm-5p3-flash`, `fireworks/minimax-m3` |
| Compatible providers | Prefix the GPT-6 or new Claude IDs above with `compatible-`; old aliases remain supported. |

---

## See Also

- [Environment Variables](Environment-Variables) — Full env var reference with defaults
- [Provider Behavior](Provider-Behavior) — DeepSeek, Kimi, MiniMax, MiMo, GLM, TokenRouter, and compatible-provider behavior details
- [Azure](Azure) — Azure Foundry alias, Kimi endpoint, and content filter
- [Deployment](Deployment) — Platform-specific deployment guides
