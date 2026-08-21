# Provider Behavior

Each provider has different routing, reasoning, vision, and configuration behavior. This page focuses on what users and operators need to know when choosing models and setting environment variables.

## Summary table

| Provider | Default model | Reasoning reuse | Vision handling | Key env vars |
|---|---|---|---|---|
| DeepSeek | `deepseek-v4-flash` | Enabled | Vision bridge | `DEEPSEEK_API_KEY`, `DEEPSEEK_REASONING_EFFORT` |
| Kimi | `kimi-k3` | Enabled | Native image/video | `KIMI_API_KEY`, `UPSTREAM_KIMI` |
| MiniMax | `MiniMax-M3` | Enabled | M3 native; M2.x bridge | `MINIMAX_API_KEY` |
| MiMo | `mimo-v2.5-pro` | Enabled | Mixed by model | `MIMO_API_KEY`, `UPSTREAM_MIMO` |
| GLM | `glm-5.2` | Enabled | `glm-5.2` bridge; visual models native | `GLM_API_KEY`, `UPSTREAM_GLM`, `GLM_REASONING_EFFORT` |
| Fireworks AI | None | Model-dependent | Native | `FIREWORKS_API_KEY`, `FIREWORKS_GLM_REASONING_EFFORT` |
| TokenRouter | None | Hit-only KV restore | Mixed by model | `TOKENROUTER_API_KEY`, `UPSTREAM_TOKENROUTER` |
| Azure OpenAI | None | Upstream state via KV | Native | `AZURE_FOUNDRY_API_KEY`, `AZURE_FOUNDRY_RESOURCE` |
| Azure Anthropic | None | Claude thinking cache via KV | Native | `AZURE_FOUNDRY_API_KEY`, `AZURE_FOUNDRY_RESOURCE` |
| OpenAI-compatible | Optional env default | Off by default | Native | `OPENAICOMPAT_API_KEY`, `UPSTREAM_OPENAICOMPAT` |
| Anthropic-compatible | Optional env default | Off by default | Native | `ANTHROPICCOMPAT_API_KEY`, `UPSTREAM_ANTHROPICCOMPAT` |

## DeepSeek

| Feature | Detail |
|---|---|
| Reasoning reuse | Enabled through KV. |
| Vision support | Text-only models use the vision bridge. |
| Reasoning effort | `DEEPSEEK_REASONING_EFFORT=high` by default; `max` is also supported. |
| Default model | `deepseek-v4-flash` (DeepSeek-V4-Flash, 1M context, dual Thinking / Non-Thinking modes. `deepseek-chat` and `deepseek-reasoner` were retired upstream on 2026-07-24.) |
| Upstream docs | [DeepSeek API](https://api-docs.deepseek.com) |

DeepSeek reasoning models need prior reasoning restored on follow-up turns. Configure KV storage for reliable multi-turn behavior.

## Kimi

| Feature | Detail |
|---|---|
| Reasoning reuse | Enabled through KV. K3 thinking is always on and prior assistant reasoning must be preserved. |
| Reasoning effort | K3 always uses `reasoning_effort: "max"`. |
| Vision support | Native image and video support. K3 media must use base64 data or `ms://` URIs, not ordinary remote HTTP URLs. |
| Context window | K3 supports up to 1,048,576 tokens. |
| Output limit | K3 `max_completion_tokens` defaults to 131,072 and supports up to 1,048,576. |
| Default model | `kimi-k3` |
| Upstream docs | [Kimi K3 guide](https://platform.moonshot.ai/docs/guide/kimi-k3-quickstart) and [Moonshot model catalog](https://platform.moonshot.ai/docs/models) |

`kimi-k3` is the recommended native Moonshot model. cursorProxy removes fixed
sampling fields and the older K2.x `thinking` object, forces maximum reasoning
effort, and preserves K3-supported forced tool choices and
`max_completion_tokens`.

| Model | Operator note |
|---|---|
| `kimi-k3` | Default and recommended model; always-on preserved thinking, 1M context, native image/video, and forced tool choice. |
| `kimi-k2.7-code` | Coding model; preserved thinking is always on upstream. |
| `kimi-k2.6` | Thinking is on by default and can preserve prior reasoning. |
| `kimi-k2.5` | Thinking is on by default. |

> [!IMPORTANT]
> Configure KV storage for K3 multi-turn chats and tool loops. Moonshot requires
> complete historical assistant messages, including their original
> `reasoning_content`.

> [!NOTE]
> Azure Foundry Kimi routes through the `kimi` provider. Set `KIMI_API_KEY` to your Azure Foundry key and `UPSTREAM_KIMI` to your Azure endpoint without the trailing `/v1/`. See [Azure](Azure) for details.

## MiniMax

### MiniMax M3

| Feature | Detail |
|---|---|
| Reasoning reuse | Enabled through KV. |
| Vision support | Native `image_url` and `video_url`. |
| Context window | 1,000,000 tokens. |
| Default model | `MiniMax-M3` |

### MiniMax M2.x

| Feature | Detail |
|---|---|
| Reasoning reuse | Enabled through KV. |
| Vision support | Text-only; uses the vision bridge. |
| Context window | 204,800 tokens. |

> [!IMPORTANT]
> MiniMax model IDs are case-sensitive. Use `MiniMax-M3`, not `minimax-m3`.

Upstream docs: [Chat Completions API](https://platform.minimax.io/docs/api-reference/text-chat-openai)

## MiMo (Xiaomi)

| Feature | Detail |
|---|---|
| Reasoning reuse | Enabled through KV. |
| Vision support | `mimo-v2.5` and `mimo-v2-omni` are natively vision-capable; other variants use the vision bridge. |
| Default model | `mimo-v2.5-pro` |
| Upstream docs | [MiMo API](https://platform.xiaomimimo.com/docs/en-US/api/chat/openai-api) |

### Standard API vs Token Plan

| Setting | Default | Token Plan |
|---|---|---|
| `UPSTREAM_MIMO` | unset, uses `https://api.xiaomimimo.com` | `https://token-plan-cn.xiaomimimo.com` |
| API key env var | `MIMO_API_KEY` | `MIMO_API_KEY` |

One deployment uses one MiMo base URL. Run separate proxy deployments if you need both standard and Token Plan endpoints at the same time.

## GLM (ZHIPU AI / Z.AI)

| Feature | Detail |
|---|---|
| Reasoning reuse | Enabled through KV when prior reasoning is available. |
| Reasoning effort | `GLM_REASONING_EFFORT=max` by default for GLM-5.2+. |
| Vision support | `glm-5.2` uses the vision bridge; allowlisted visual GLM models are forwarded natively. |
| Default model | `glm-5.2` |
| Default upstream | `https://open.bigmodel.cn/api/coding/paas/v4` |
| Global endpoint | Set `UPSTREAM_GLM=https://api.z.ai/api/coding/paas/v4` |
| Upstream docs | [Z.AI Developer Docs](https://docs.z.ai) / [ZHIPU AI Docs](https://docs.bigmodel.cn) |

Allowed `GLM_REASONING_EFFORT` values are `max`, `xhigh`, `high`, `medium`, `low`, `minimal`, and `none`. Older GLM models that do not support reasoning effort ignore this behavior.

## Azure Foundry

Azure providers use format adapters and server-side state rather than the same reasoning bridge used by DeepSeek/Kimi/MiniMax/MiMo/GLM.

| Provider | API | Auth env vars | State behavior |
|---|---|---|---|
| Azure OpenAI (`gpt-*`, `o*`) | Responses API | `AZURE_FOUNDRY_API_KEY`, `AZURE_FOUNDRY_RESOURCE` | KV can store response IDs for `previous_response_id` chaining. |
| Azure Anthropic (`claude*`) | Messages API | `AZURE_FOUNDRY_API_KEY`, `AZURE_FOUNDRY_RESOURCE` | KV can store Claude thinking blocks for reuse. |

See [Azure](Azure) for alias setup, Azure Foundry Kimi, and content-filter troubleshooting.

## Fireworks AI

Fireworks hosts open-source models through an OpenAI-compatible API.

| Feature | Detail |
|---|---|
| Routing | Use the `fireworks/` prefix or fully qualified Fireworks model IDs. |
| Reasoning reuse | Applied for known reasoning-capable families and explicit preservation settings. |
| Vision bridge | Not applied by default. |
| Default model | None; specify a model. |
| Auth header | `Authorization: Bearer <FIREWORKS_API_KEY>` |
| Upstream docs | [Fireworks AI Docs](https://docs.fireworks.ai) |

Examples:

| Client model ID | Routes to |
|---|---|
| `cursorproxy/fireworks/kimi-k2p7-code` | Fireworks AI |
| `cursorproxy/kimi-k2.7-code` | Moonshot / Kimi |
| `cursorproxy/fireworks/deepseek-v3p2` | Fireworks AI |
| `cursorproxy/deepseek-v4-flash` | DeepSeek |

For Fireworks-hosted GLM 5.2, `FIREWORKS_GLM_REASONING_EFFORT` can set the effective reasoning tier. This setting is independent of the native GLM provider's `GLM_REASONING_EFFORT`.

## TokenRouter (PaleBlueDot)

TokenRouter is a Chat Completions gateway. cursorProxy matches first-version family prefixes and forwards the client catalog ID unchanged (including `-free` and dated stamps). It does not advertise the rest of TokenRouter's catalog.

| Feature | Detail |
|---|---|
| Routing | Prefixes `moonshotai/kimi-k3*`, `deepseek/deepseek-v4-pro*`, `deepseek/deepseek-v4-flash*`, `qwen/qwen3.8-max*`, `z-ai/glm-5.2*`, `z-ai/glm-5.3*`, or a `tokenrouter/` prefix. Matched before native Kimi, DeepSeek, and GLM. |
| Default model | None; an unknown stem returns HTTP 400 `tokenrouter_model_unsupported`. If TokenRouter rejects an allowlisted ID, that upstream 400 is returned as-is. |
| Reasoning reuse | Hit-only KV restore, scoped per forwarded catalog ID. Configure KV for multi-turn chats and tool loops. |
| Vision | K3 and Qwen3.8-Max receive images natively as base64 data. DeepSeek V4 and GLM 5.2/5.3 use the vision bridge. |
| Auth header | `Authorization: Bearer <TOKENROUTER_API_KEY>` |
| Upstream docs | [TokenRouter docs](https://www.tokenrouter.com/docs) |

| Client model ID | Routes to | Notes |
|---|---|---|
| `cursorproxy/moonshotai/kimi-k3` | TokenRouter | K3 sanitizer: always-on thinking, `reasoning_effort: max`, no `thinking` object. |
| `cursorproxy/kimi-k3` | Moonshot / Kimi | Native Kimi path is unchanged. |
| `cursorproxy/deepseek/deepseek-v4-flash-0731` | TokenRouter | Vision bridge; tool requests replay historical reasoning. |
| `cursorproxy/deepseek-v4-flash` | DeepSeek | Native DeepSeek path is unchanged. |
| `cursorproxy/qwen/qwen3.8-max` | TokenRouter | Native images. Cursor `thinking` is stripped. Client `reasoning_effort` is clamped to `xhigh`, `medium`, or `low` (`max`/`high` → `xhigh`). DashScope `enable_thinking` / `preserve_thinking` are not injected. |
| `cursorproxy/z-ai/glm-5.2` | TokenRouter | Vision bridge. Cursor `thinking` is stripped. Valid client `reasoning_effort` (`max`/`xhigh`/`high`/`medium`/`low`/`minimal`/`none`) is forwarded unchanged; invalid values are dropped. GLM-native `thinking` / `tool_stream` and DashScope `enable_thinking` / `preserve_thinking` are not injected. `max_completion_tokens` is not remapped to `max_tokens`. |
| `cursorproxy/z-ai/glm-5.3` | TokenRouter | Same GLM policy as 5.2. Tried even if TokenRouter has not listed the model; an upstream 400 is returned as-is. |
| `cursorproxy/glm-5.2` | GLM (ZHIPU AI / Z.AI) | Native GLM path is unchanged. |

`developer` roles are rewritten to `system` because TokenRouter rejects `developer`. Native DeepSeek `thinking` / `DEEPSEEK_REASONING_EFFORT` injection is not applied on this gateway.

Advertise chosen IDs (including `-free` variants) with `CURSORPROXY_MODELS`. Optional `UPSTREAM_TOKENROUTER` accepts the base URL with or without a trailing `/v1`.

## OpenAI-compatible (`openaicompat`)

Use `openaicompat` for endpoints that speak OpenAI Chat Completions or, when enabled, OpenAI Responses.

| Feature | Detail |
|---|---|
| Default mode | Chat Completions passthrough. |
| Model aliases | `compatible-gpt-5.6` → `gpt-5.6-sol`; legacy `compatible-gpt-5.5`, `cursor-openai-5.5` |
| Reasoning cache | Off by default; opt in with `OPENAICOMPAT_REASONING_CACHE=true` in Chat mode. |
| Chat cache modes | `facade` or `remote` with `OPENAICOMPAT_CHAT_CACHE_MODE`. |
| Responses mode | `OPENAICOMPAT_WIRE_API=responses` routes chat requests to upstream `/v1/responses`. |
| Reasoning effort | In Responses mode, `OPENAICOMPAT_REASONING_EFFORT=max` opts GPT-5.6 Sol into its highest single-model, quality-first effort. GPT-5.5 requests fall back to `xhigh` because GPT-5.5 does not support `max`. `ultra` is multi-agent orchestration, not an effort value; support remains model- and upstream-dependent. |

See [Compatible Providers](Compatible-Providers) for setup recipes and cache-mode selection.

## Anthropic-compatible (`anthropiccompat`)

Use `anthropiccompat` for endpoints that speak Anthropic Messages API.

| Feature | Detail |
|---|---|
| Model aliases | `compatible-claude-sonnet-4-6`, `compatible-claude-opus-4-6` |
| Auth modes | `api-key` or `bearer` via `ANTHROPICCOMPAT_AUTH_MODE` |
| Response format | Anthropic responses are returned to clients in OpenAI-compatible format. |
| Thinking cache | Off by default; opt in with `ANTHROPICCOMPAT_THINKING_CACHE=true`. |

See [Compatible Providers](Compatible-Providers) for setup recipes.
