# Provider Behavior

Each provider has different routing, reasoning, vision, and configuration behavior. This page focuses on what users and operators need to know when choosing models and setting environment variables.

## Summary table

| Provider | Default model | Reasoning reuse | Vision handling | Key env vars |
|---|---|---|---|---|
| DeepSeek | `deepseek-flash` | Enabled | Flash native; V4 Pro bridge | `DEEPSEEK_API_KEY`, `DEEPSEEK_REASONING_EFFORT` |
| Kimi | `kimi-k3` | Enabled | Native image/video | `KIMI_API_KEY`, `UPSTREAM_KIMI` |
| MiniMax | `MiniMax-M3` | Enabled | M3 native; M2.x bridge | `MINIMAX_API_KEY` |
| MiMo | `mimo-v2.6-pro` | Enabled | V2.6 Pro/Flash/Pro Ultraspeed native; legacy V2.5 Pro bridge | `MIMO_API_KEY`, `UPSTREAM_MIMO` |
| GLM | `glm-5.3` | Enabled | 5.3 bridge; Flash/FlashX native | `GLM_API_KEY`, `UPSTREAM_GLM`, `GLM_REASONING_EFFORT` |
| Fireworks AI | None | Model-dependent | GLM-5p3 bridge; multimodal models native | `FIREWORKS_API_KEY`, `FIREWORKS_GLM_REASONING_EFFORT` |
| TokenRouter | None | Hit-only KV restore | Mixed by model | `TOKENROUTER_API_KEY`, `UPSTREAM_TOKENROUTER` |
| Azure OpenAI | None | Upstream state via KV | Native | `AZURE_FOUNDRY_API_KEY`, `AZURE_FOUNDRY_RESOURCE` |
| Azure Anthropic | `claude-sonnet-5-5` | Claude thinking cache via KV | Native | `AZURE_FOUNDRY_API_KEY`, `AZURE_FOUNDRY_RESOURCE` |
| OpenAI-compatible | Optional env default | Off by default | Native | `OPENAICOMPAT_API_KEY`, `UPSTREAM_OPENAICOMPAT` |
| Anthropic-compatible | Optional env default | Off by default | Native | `ANTHROPICCOMPAT_API_KEY`, `UPSTREAM_ANTHROPICCOMPAT` |

## DeepSeek

| Feature | Detail |
|---|---|
| Reasoning reuse | Enabled through KV. |
| Vision support | `deepseek-flash` receives images directly. `deepseek-v4-pro` uses the bridge. On the official API, legacy `deepseek-v4-flash` and `deepseek-v4-flash-vision-exp` redirect to Flash and also receive images directly. Custom endpoints keep their legacy bridge behavior. |
| Reasoning effort | `low`, `high` (default), or `max` through `DEEPSEEK_REASONING_EFFORT`. The proxy keeps thinking enabled. |
| Default model | `deepseek-flash` (V4.1 Flash). Explicit `deepseek-v4-pro` remains available. |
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
| `kimi-k2.7-code`, `kimi-k2.7-code-highspeed` | Coding models; preserved thinking is always on upstream. Both use fixed sampling and automatic tool choice. |
| `kimi-k2.6` | Thinking is on by default and can preserve prior reasoning. |

> [!IMPORTANT]
> Configure KV storage for K3 multi-turn chats and tool loops. Moonshot requires
> complete historical assistant messages, including their original
> `reasoning_content`.

> [!NOTE]
> Azure Foundry Kimi routes through the `kimi` provider. Set `KIMI_API_KEY` to your Azure Foundry key and `UPSTREAM_KIMI` to your Azure endpoint without the trailing `/v1/`. See [Azure](Azure) for details.

## MiniMax

`MiniMax-M3.1-Flash-Preview` is opt-in and currently requires M Plan/MiniMax Code preview access. It uses adaptive thinking with `low`, `medium`, `high`, `xhigh`, or `max` effort (default `max`). Disabling thinking or split reasoning returns HTTP 400. `MiniMax-M3` remains the default and still supports disabled thinking. The proxy reuses both current string reasoning and legacy structured reasoning; existing M2.7 and M2.7-highspeed routes remain available. See the [MiniMax model guide](https://platform.minimax.io/docs/guides/models-intro).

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
| Vision support | `mimo-v2.6-pro`, `mimo-v2.6-flash` and `mimo-v2.6-pro-ultraspeed` accept native images without a separate vision backend. Legacy `mimo-v2.5-pro` uses the bridge; legacy multimodal routes remain recognized. |
| Default model | `mimo-v2.6-pro`; thinking is enabled by the proxy. |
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
| Reasoning effort | Standard API: GLM-5.3, Flash and FlashX accept `low`, `high`, `max` (default). Coding Plan: GLM-5.3 and Flash also accept `none`, `minimal`, `medium`, `xhigh`; see mappings below. Thinking is always on. |
| Vision support | `glm-5.3` uses the bridge; `glm-5.3-flash` and `glm-5.3-flashx` receive images directly. |
| Default model | `glm-5.3` |
| Default upstream | `https://open.bigmodel.cn/api/coding/paas/v4` |
| Global endpoint | Set `UPSTREAM_GLM=https://api.z.ai/api/coding/paas/v4` |
| Upstream docs | [Z.AI Developer Docs](https://docs.z.ai) / [ZHIPU AI Docs](https://docs.bigmodel.cn) |

`GLM_REASONING_EFFORT` overrides the client effort, then the default applies. On both Z.AI and ZHIPU Coding Plan endpoints, GLM-5.3 and Flash map `none`/`minimal`/`low` to `low`, `medium`/`high` to `high`, and `xhigh`/`max` to `max`. The proxy forwards the chosen value for upstream mapping; `none` and `minimal` do not disable thinking. Standard API endpoints accept only `low`, `high`, and `max`. Invalid explicit values for the selected endpoint, or disabled thinking, return HTTP 400. FlashX remains unavailable on Coding Plan. See the [Z.AI thinking guide](https://docs.z.ai/guides/capabilities/thinking) and [ZHIPU thinking guide](https://docs.bigmodel.cn/cn/guide/capabilities/thinking).

GLM-5.2 and custom gateways retain the broader `max`, `xhigh`, `high`, `medium`, `low`, `minimal`, `none` behavior; pre-5.2 models have effort stripped.

`glm-5.3-flashx` requires the standard endpoint, such as `UPSTREAM_GLM=https://api.z.ai/api/paas/v4`; Coding Plan requests return a clear HTTP 400. `glm-5.3-flash` is available on Coding Plan. See [GLM 5.3](https://docs.z.ai/guides/llm/glm-5.3) and [Flash/FlashX](https://docs.z.ai/guides/llm/glm-5.3-flash).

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
| Vision bridge | Applied to text-only `accounts/fireworks/models/glm-5p3`. Other documented multimodal examples receive images directly. |
| Default model | None; specify a model. |
| Auth header | `Authorization: Bearer <FIREWORKS_API_KEY>` |
| Upstream docs | [Fireworks AI Docs](https://docs.fireworks.ai) |

Examples:

| Client model ID | Routes to |
|---|---|
| `cursorproxy/fireworks/kimi-k3` | `accounts/fireworks/models/kimi-k3` |
| `cursorproxy/fireworks/deepseek-v4p1-flash` | `accounts/fireworks/models/deepseek-v4p1-flash` |
| `cursorproxy/fireworks/glm-5p3` | `accounts/fireworks/models/glm-5p3` |
| `cursorproxy/fireworks/glm-5p3-flash` | `accounts/fireworks/models/glm-5p3-flash` |
| `cursorproxy/fireworks/minimax-m3` | `accounts/fireworks/models/minimax-m3` |

For Fireworks-hosted GLM 5.2, `FIREWORKS_GLM_REASONING_EFFORT` can set the effective reasoning tier. This setting is independent of the native GLM provider's `GLM_REASONING_EFFORT`.

That override remains limited to GLM 5.2. Current hosted models preserve the client effort or use Fireworks' default; native Kimi/GLM restrictions do not apply. Check the [Fireworks quickstart](https://docs.fireworks.ai/getting-started/quickstart) and [serverless catalog](https://docs.fireworks.ai/serverless/pricing) for your account's available models.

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

The October refresh does not expand TokenRouter's catalog. New IDs need authenticated catalog verification; native vendor model availability does not establish gateway availability.

## OpenAI-compatible (`openaicompat`)

Use `openaicompat` for endpoints that speak OpenAI Chat Completions or, when enabled, OpenAI Responses.

| Feature | Detail |
|---|---|
| Default mode | Chat Completions passthrough. |
| Model aliases | `compatible-gpt-6.1-sol`, `compatible-gpt-6-astra`, `compatible-gpt-6-luna` forward the exact ID after `compatible-`. Existing GPT-5 aliases keep their targets. |
| Reasoning cache | Off by default; opt in with `OPENAICOMPAT_REASONING_CACHE=true` in Chat mode. |
| Chat cache modes | `facade` or `remote` with `OPENAICOMPAT_CHAT_CACHE_MODE`. |
| Responses mode | `OPENAICOMPAT_WIRE_API=responses` routes chat requests to upstream `/v1/responses`. |
| Reasoning effort | In Responses mode, `OPENAICOMPAT_REASONING_EFFORT=max` opts GPT-5.6 Sol into its highest single-model, quality-first effort. GPT-5.5 requests fall back to `xhigh` because GPT-5.5 does not support `max`. `ultra` is multi-agent orchestration, not an effort value; support remains model- and upstream-dependent. |

See [Compatible Providers](Compatible-Providers) for setup recipes and cache-mode selection.

## Anthropic-compatible (`anthropiccompat`)

Use `anthropiccompat` for endpoints that speak Anthropic Messages API.

| Feature | Detail |
|---|---|
| Model aliases | `compatible-claude-sonnet-5-5`, `compatible-claude-opus-5-5`, `compatible-claude-haiku-5-5`, `compatible-claude-fable-5-1`. Older aliases remain available. |
| Auth modes | `api-key` or `bearer` via `ANTHROPICCOMPAT_AUTH_MODE` |
| Response format | Anthropic responses are returned to clients in OpenAI-compatible format. |
| Thinking cache | Off by default; opt in with `ANTHROPICCOMPAT_THINKING_CACHE=true`. |

See [Compatible Providers](Compatible-Providers) for setup recipes.

## Retirement and migration notes — October 18, 2026

These changes update defaults and recommendations. They do not remove explicitly configured IDs from `CURSORPROXY_MODELS`, rewrite legacy aliases, or edit production environment settings. Upstream providers can still reject retired IDs.

| Provider | Operator action |
|---|---|
| DeepSeek | Replace retired `deepseek-chat` / `deepseek-reasoner` with `deepseek-flash` or V4 Pro. Their shutdown was July 24. Official old Flash aliases currently redirect; prefer the canonical new ID. [Updates](https://api-docs.deepseek.com/updates) |
| MiMo | Replace V2.5 Pro/V2.5 catalog entries with V2.6 choices before **October 21, 2026, 10:00 UTC+8**. Automatic migration began October 14; explicit old IDs are scheduled to stop working. [MiMo platform](https://platform.xiaomimimo.com/) |
| Kimi | Remove K2.5 and moonshot-v1 recommendations (retired August 31), plus earlier K2 preview/thinking IDs. K3, K2.7 Code/Highspeed and K2.6 remain the supported choices here. [Models](https://platform.moonshot.ai/docs/models) |
| Fireworks | Replace removed serverless GLM 5.2, Kimi K2.6/K2.7 Code and older dated V4 Flash/Pro examples with the current IDs above. September 25 serverless removals do not establish dedicated deployment retirement. [Serverless models](https://docs.fireworks.ai/serverless/pricing) |
| OpenAI | Prefer GPT-6 for new setups. Older GPT-4o/4.1 snapshots have January 14, 2027 retirement notices; check the exact ID. GPT-5.5/5.6 aliases remain supported. Azure has a separate deployment lifecycle. [OpenAI deprecations](https://developers.openai.com/api/docs/deprecations) |
| Claude | Move new setups to the listed 5.x models; Sonnet 4.5 retirement is November 30. Sonnet/Opus 4.6 routes remain available. [Claude deprecations](https://platform.claude.com/docs/en/about-claude/model-deprecations) |
| MiniMax | Keep M3 as the default; enable M3.1 Preview only with access. M2.7/highspeed remain available; older M2 recommendations are legacy, with no shutdown date asserted here. |
