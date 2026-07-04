# Provider Behavior

Each provider has unique reasoning, vision, and parameter handling characteristics. This page documents the proxy's automatic behavior for each.

---

## DeepSeek

| Feature | Detail |
|---|---|
| **Reasoning field** | `reasoning_content` (string, accumulated per delta) |
| **KV cache threshold** | 256-char minimum delta before snapshot |
| **Request injection** | `thinking: { type: "enabled" }` on every request |
| **Reasoning effort** | `DEEPSEEK_REASONING_EFFORT` → `high` (default) or `max` |
| **Vision support** | Text-only — images always converted via vision bridge |
| **Placeholder on KV miss** | `"(prior reasoning unavailable)"` |
| **Default model** | `deepseek-chat` |
| **Upstream docs** | [DeepSeek API](https://api-docs.deepseek.com) |

---

## Kimi

| Feature | Detail |
|---|---|
| **Reasoning field** | `reasoning_content` (string, accumulated per delta) |
| **KV cache threshold** | 256-char minimum delta before snapshot |
| **Vision support** | Natively vision-capable — images and video forwarded as-is |
| **Placeholder on KV miss** | `"(prior reasoning unavailable)"` |
| **Default model** | `kimi-k2.7-code` (`kimi-latest` discontinued) |
| **Request sanitization** | `sanitizeKimiBody()` in `lib/kimi.js` (shared across Vercel, EdgeOne, Docker) |
| **Upstream docs** | [Moonshot API](https://platform.moonshot.ai) |

### Kimi K2.x thinking models

| Model | Thinking | Proxy `thinking` handling |
|---|---|---|
| `kimi-k2.7-code` | Always on; Preserved Thinking always on | Omit `thinking` param entirely |
| `kimi-k2.6` | On by default; supports `keep: "all"` | Inject `{ type: "enabled", keep: "all" }` unless client disables |
| `kimi-k2.5` | On by default | Inject `{ type: "enabled" }` when omitted |

All K2.x tiers also strip fixed sampling params (`temperature`, `top_p`, `n`, penalties), coerce unsupported `tool_choice` to `auto`, and floor low `max_tokens` to 16k.

> [!NOTE]
> **Azure Foundry Kimi** routes through the `kimi` provider. Set `KIMI_API_KEY` to your Azure Foundry key and `UPSTREAM_KIMI` to your Azure endpoint without the trailing `/v1/`. See [[Azure]] for configuration details. K2.x sanitization applies when the deployment name matches `kimi-k2.7-code`, `kimi-k2.6`, or `kimi-k2.5`.

---

## MiniMax

### MiniMax M3 (default)

| Feature | Detail |
|---|---|
| **Reasoning field** | `reasoning_details` (object/array, full replacement per delta) |
| **KV cache threshold** | 1-char (whole-object delta replacement) |
| **Thinking control** | `thinking: { type: "adaptive" | "disabled" }` injected when client omits it |
| **Vision support** | Native `image_url` + `video_url` — vision bridge bypassed |
| **Context window** | 1,000,000 tokens |
| **Request injection** | `reasoning_split: true` + `thinking: { type: "adaptive" }` (when omitted) |
| **Placeholder on KV miss** | `[{ type: "text", text: "(prior reasoning unavailable)" }]` |
| **Default model** | `MiniMax-M3` |

### MiniMax M2.x

| Feature | Detail |
|---|---|
| **Reasoning field** | `reasoning_details` (same as M3) |
| **Vision support** | Text-only — vision bridge always applied |
| **Request injection** | `reasoning_split: true` only |
| **Context window** | 204,800 tokens |

> [!TIP]
> M3 is the default when no model is specified. M2.x models are preserved for existing workflows — just specify `MiniMax-M2.7` in your request.

> [!IMPORTANT]
> **Model IDs are case-sensitive.** Use `MiniMax-M3` (not `minimax-m3`). The proxy forwards the name verbatim; lowercase will be rejected.

**Upstream docs:** [Chat Completions API](https://platform.minimax.io/docs/api-reference/text-chat-openai)

---

## MiMo (Xiaomi)

| Feature | Detail |
|---|---|
| **Reasoning field** | `reasoning_content` (string, accumulated per delta) |
| **Request injection** | `thinking: { type: "enabled" }` on every request |
| **Vision support** | `mimo-v2.5`, `mimo-v2-omni` natively vision-capable; all other variants use vision bridge |
| **Default model** | `mimo-v2.5-pro` |
| **Upstream docs** | [MiMo API](https://platform.xiaomimimo.com/docs/en-US/api/chat/openai-api) |

### Standard API vs Token Plan

| Setting | Default | Token Plan |
|---|---|---|
| `UPSTREAM_MIMO` | (unset) → `https://api.xiaomimimo.com` | `https://token-plan-cn.xiaomimimo.com` |
| `Host` header | `api.xiaomimimo.com` | `token-plan-cn.xiaomimimo.com` |

Both use the same `MIMO_API_KEY` env var and `/v1/chat/completions` path. One deployment picks **one** base URL — run two proxy instances to serve both.

---

## GLM (ZHIPU AI / Z.AI)

| Feature | Detail |
|---|---|
| **Reasoning field** | `reasoning_content` (string, accumulated per delta) |
| **Request injection** | `thinking: { type: "enabled", clear_thinking: false }` when omitted |
| **Reasoning effort** | `GLM_REASONING_EFFORT` → `max` (default), `xhigh`, `high`, `medium`, `low`, `minimal`, `none`. GLM-5.2+ only. |
| **Vision support** | `glm-5.2` uses the vision bridge; allowlisted visual GLM models such as `glm-5v-turbo` are forwarded natively |
| **Default model** | `glm-5.2` |
| **Placeholder on KV miss** | None. The proxy leaves prior assistant content unchanged and sets `thinking.clear_thinking: true` for that request |
| **Request sanitization** | `sanitizeGlmBody()` in `lib/glm.js` (shared across Vercel, EdgeOne, Docker) |
| **Default upstream** | ZHIPU China Coding Plan `https://open.bigmodel.cn/api/coding/paas/v4` |
| **Global upstream override** | `UPSTREAM_GLM=https://api.z.ai/api/coding/paas/v4` |
| **Upstream docs** | [Z.AI Developer Docs](https://docs.z.ai) / [ZHIPU AI Docs](https://docs.bigmodel.cn) |

GLM uses an OpenAI-compatible Chat Completions shape, but its Coding Plan base URL
already includes `/api/coding/paas/v4`. The proxy appends `/chat/completions`
directly rather than adding `/v1`.

### GLM-5.2 request sanitization

`sanitizeGlmBody()` in `lib/glm.js` runs before reasoning injection:

- `GLM-5.2` is accepted and forwarded upstream as `glm-5.2`.
- `max_completion_tokens` is remapped to `max_tokens`.
- Unsupported forced-tool choices are coerced to `auto`; `tool_choice: "none"` removes tools so the model cannot call them.
- Streaming tool requests get `tool_stream: true` when omitted.
- Officially supported Chat Completions parameters are preserved; unsupported extras are stripped.

### Reasoning effort (GLM-5.2+)

Per [Z.AI docs](https://docs.z.ai/guides/overview/concept-param), GLM-5.2+
accepts a `reasoning_effort` parameter that controls chain-of-thought depth
when `thinking.type === "enabled"`. The proxy resolves it as follows
(precedence highest first):

1. `GLM_REASONING_EFFORT` env var — when set to one of `max`, `xhigh`, `high`,
   `medium`, `low`, `minimal`, `none`.
2. Client-sent `reasoning_effort` — when it is in the allowed set.
3. Default `max`.

Invalid client values are coerced to `max` and logged once via the
`GLM_INVALID_EFFORT` diagnostic. For older GLM models (4.5/4.6/4.7/5/5.1) any
client-sent `reasoning_effort` is deleted before forwarding so the upstream
does not reject the request.

> [!NOTE]
> Upstream compatibility mappings (per Z.AI docs): `xhigh` is treated as
> `max`, `medium`/`low` as `high`, and `none`/`minimal` cause the model to
> skip thinking entirely. The proxy passes the value through verbatim; the
> mapping happens upstream.

### Preserved thinking

GLM preserved thinking requires prior `reasoning_content` to be returned complete
and unmodified. The proxy caches and replays GLM reasoning when available, but on
KV miss it leaves the assistant message unchanged instead of injecting
`"(prior reasoning unavailable)"`, then clears preserved thinking for that request
with `thinking.clear_thinking: true`.

---

## Azure Foundry

Azure providers use format adapters and server-side state rather than proxy-level reasoning injection.

| Provider | API | Auth header | Reasoning caching |
|---|---|---|---|
| Azure OpenAI (`gpt-*`, `o*`) | Responses API | `api-key` | `previous_response_id` via KV |
| Azure Anthropic (`claude*`) | Messages API | `x-api-key` | `claude_thinking:asst:` KV keys |

See [[Azure]] for detailed Azure configuration, alias setup, and troubleshooting.

---

## Fireworks AI

Fireworks hosts open-source models (Kimi K2p7, DeepSeek, GLM 5p2, etc.) via an OpenAI-compatible API. The proxy passes requests through with minimal changes — no body sanitization, no vision bridge, and no SSE mapping. Reasoning caching and re-injection work the same as for DeepSeek/Kimi/GLM (using `reasoning_content`).

### Provider disambiguation

Some models are available on both Fireworks and their original provider. The `fireworks/` model prefix selects Fireworks:

| Client model ID | Routes to |
|---|---|
| `cursorproxy/fireworks/kimi-k2p7-code` | Fireworks AI |
| `cursorproxy/kimi-k2.7-code` | Moonshot / Kimi (unchanged) |
| `cursorproxy/fireworks/deepseek-v3p2` | Fireworks AI |
| `cursorproxy/deepseek-chat` | DeepSeek (unchanged) |
| `cursorproxy/fireworks/glm-5p2` | Fireworks AI |
| `cursorproxy/glm-5.2` | GLM / ZHIPU AI (unchanged) |

### Model ID mapping

Fireworks expects model IDs in the `accounts/fireworks/models/<name>` format. The proxy rewrites `fireworks/<name>` → `accounts/fireworks/models/<name>` before forwarding. **Bare model names** sent via `/fireworks/v1` without the `fireworks/` prefix (e.g. `model: "kimi-k2p7-code"`) are also wrapped automatically. **Custom model IDs** (`accounts/<account>/models/<model>`) and fully qualified Fireworks model IDs are preserved as-is and automatically routed to the Fireworks provider. The response `model` field is restored to `cursorproxy/fireworks/<name>` so clients see the model they asked for.

### GLM 5.2 reasoning effort

Fireworks-hosted GLM 5.2 (`accounts/fireworks/models/glm-5p2`) supports two effective reasoning tiers via `reasoning_effort`: `max` (default, deep reasoning) and `high` (enhanced reasoning). The Fireworks API also accepts compatibility values that collapse upstream — `xhigh` and `max` both select Max, `low` and `medium` both collapse to `high`, and `none` or `false` disables thinking. The proxy resolves the effort before forwarding with precedence:

1. `FIREWORKS_GLM_REASONING_EFFORT` env var — set to `max` or `high` for the intended tier (`xhigh`/`low`/`medium` accepted but collapsed; `none` disables thinking).
2. Client-sent `reasoning_effort` — strings (`max`, `xhigh`, `high`, `medium`, `low`, `none`), booleans (`false` → `none`, `true` → `medium` which collapses to `high`), or positive integers (preserved as a hard token budget).
3. Default `max`.

`minimal` is intentionally omitted because it is not a valid Fireworks effort level. Invalid client values are coerced to `max` and logged via the `FIREWORKS_GLM_INVALID_EFFORT` diagnostic. The handling is scoped to the documented Fireworks GLM 5.2 IDs only; older Fireworks GLM models, non-GLM Fireworks models, and future/unverified GLM versions pass through unchanged. This is independent of the native GLM provider's `GLM_REASONING_EFFORT` setting.

### Behavior summary

| Feature | Detail |
|---|---|
| **Reasoning bridge** | Applied for reasoning-capable model families (DeepSeek, Kimi, GLM, MiniMax, Qwen, GPT-OSS), regardless of account prefix. **Explicit preservation** (`reasoning_history: "preserved"` or `thinking.keep: "all"` with `thinking.type: "enabled"`) enables injection for any custom-named model. Ordinary models without the family prefix or explicit preservation skip injection. Caches are scoped per model. **Hit-only restoration:** no placeholder on cache miss. **Reasoning-disabled skip:** `reasoning_history: "disabled"`, `reasoning_effort: "none"` or `false`, `thinking.type: "disabled"`, or model suffix `-no-thinking`. **Interleaved mode:** explicit `"interleaved"` or model-default interleaved (Kimi K2p0–K2p6 / K2.0–K2.6, GLM 4.x / 4p_x, MiniMax M2, DeepSeek V4) skips injection on user-ending requests and limits tool-ending requests to turns after the last user message. `reasoning_history: null` is treated the same as omitted. |
| **Vision bridge** | Not applied — most Fireworks-hosted models support vision natively |
| **Body sanitization** | None — Fireworks is fully OpenAI-compatible, pure passthrough |
| **Thinking injection** | Not applied — models manage their own thinking configuration |
| **Default model** | None — model must always be specified |
| **Auth header** | `Authorization: Bearer <FIREWORKS_API_KEY>` |
| **Upstream docs** | [Fireworks AI Docs](https://docs.fireworks.ai) |

---

## OpenAI-Compatible (`openaicompat`)

A generic passthrough provider for any endpoint speaking the OpenAI Chat Completions API. Anthropic-flat tools are normalized to OpenAI `{type:"function", function:{...}}` shape before forwarding; no thinking injection, no vision bridge. Use `compatible-gpt-5.5` model aliases for Cursor model picker routing, or send requests directly to `/openaicompat/v1/chat/completions`.

### Model aliases

| Cursor model picker | Sent upstream as | Response model |
|---|---|---|
| `compatible-gpt-5.5` | `gpt-5.5` | `cursorproxy/compatible-gpt-5.5` |
| `cursor-openai-5.5` | `gpt-5.5` | `cursorproxy/cursor-openai-5.5` |

Use `cursor-openai-5.5` when you want the `openaicompat` provider but do not want Cursor to treat the model as a native OpenAI GPT-5.x model. Because the alias avoids the `gpt-` prefix, Cursor will not send Responses-native tools such as `apply_patch`, making it a better match for `OPENAICOMPAT_WIRE_API=chat` deployments where the upstream only supports Chat Completions.

### Configuration

| Env Var | Purpose |
|---|---|
| `OPENAICOMPAT_API_KEY` | API key — sent as `Authorization: Bearer <key>` |
| `UPSTREAM_OPENAICOMPAT` | Base URL (default: `https://api.openai.com`). A trailing `/v1` is tolerated. |
| `OPENAICOMPAT_DEFAULT_MODEL` | Default model when client omits it |
| `OPENAICOMPAT_REASONING_CACHE` | Set to `true` to enable reasoning bridge caching (opt-in; chat mode only) |
| `OPENAICOMPAT_WIRE_API` | `chat` (default) or `responses` — selects wire format. `responses` routes to upstream `/v1/responses` and enables `previous_response_id` chaining via KV. See [Compatible Providers — Responses API Mode](https://github.com/lqdflying/cursorProxy/wiki/Compatible-Providers#responses-api-mode). |
| `OPENAICOMPAT_CHAT_CACHE_MODE` | Chat mode only. `facade` normalizes raw Chat cache-hit usage and forces upstream stream usage chunks. `remote` also injects/preserves a stable `prompt_cache_key` and forwards a matching `Session_id` header so the upstream owns state/cache mapping. Ignored in Responses mode. |
| `OPENAICOMPAT_CACHE_HIT_MODE` | Responses mode only. `sub2api` adds prompt cache keys, session anchors, stale-ID cleanup, and unsupported-scope TTLs. Ignored in Chat mode. |
| `OPENAICOMPAT_REASONING_EFFORT` | Chat and Responses modes. Force `none`, `minimal`, `low`, `medium`, `high`, or `xhigh`; Chat mode forwards flat `reasoning_effort`, while Responses mode forwards nested `reasoning.effort`. Overrides client effort. |

### Behavior summary

| Feature | Detail |
|---|---|
| **Reasoning bridge** | Off by default. Set `OPENAICOMPAT_REASONING_CACHE=true` to enable (Chat Completions mode only). |
| **Vision bridge** | Not applied — upstream handles vision natively |
| **Body sanitization** | Chat mode: pure passthrough (Anthropic-flat tools `{name, input_schema}` are wrapped to `{type:"function", function:{...}}`). Responses mode: Responses API sanitization (allowlist, `max_tokens`→`max_output_tokens`, `reasoning_effort`→`reasoning.effort`) while preserving plain string message content. Already-structured `{type:"text"}` content array parts are rewritten to Responses-legal `input_text` / `output_text`; Azure-only string wrapping is not applied. |
| **Chat cache modes** | Opt-in via `OPENAICOMPAT_WIRE_API=chat` + `OPENAICOMPAT_CHAT_CACHE_MODE=facade` or `remote`. `facade` keeps raw Chat Completions upstream, forces `stream_options.include_usage=true` on streams, and normalizes cache-hit counters into `usage.prompt_tokens_details.cached_tokens`. `remote` adds/preserves `prompt_cache_key` and forwards `Session_id` for an upstream-owned state/cache mapping. `OPENAICOMPAT_REASONING_EFFORT` can force flat `reasoning_effort` in any Chat cache mode. Neither mode uses local KV chaining, message trimming, or `previous_response_id`. |
| **Responses API mode** | Opt-in via `OPENAICOMPAT_WIRE_API=responses`. Routes to upstream `/v1/responses`, converts `messages`→`input`, and attempts `previous_response_id` chaining under the `oairesp:` KV namespace. `OPENAICOMPAT_REASONING_EFFORT` can force nested `reasoning.effort`. If a mixed function-tool + native custom-tool request gets an upstream 5xx, retries once without native `custom`/`apply_patch` tools. If the gateway rejects HTTP `previous_response_id` as WebSocket-only, retries stateless with full input and marks the scope stateless-only for the current process. Cursor `Subagent` tool calls have known cloud-only args stripped for local-session compatibility. Requires KV backend for chaining-capable gateways. |
| **Tool normalization** | Chat mode wraps Anthropic-flat tools and native Responses `custom` tools into OpenAI `{type:"function", function:{...}}` shape. `apply_patch` is dropped because it is a Responses API built-in that Chat Completions models do not reliably invoke; Cursor falls back to standard editing tools (`edit_file`, `search_replace`, `write`). Responses mode preserves native Responses tool definitions instead. |
| **Thinking injection** | None |
| **Auth header** | `Authorization: Bearer <OPENAICOMPAT_API_KEY>` |

### Cache mode selection

Use `.cursor/skills/cursorproxy-provider-probe` before choosing cache settings for a new OpenAI-compatible upstream. Pick one best runtime mode per deployment from provider-dashboard-confirmed behavior:

- Use `OPENAICOMPAT_WIRE_API=chat` with `OPENAICOMPAT_CHAT_CACHE_MODE=remote` when Chat Completions cache is confirmed through `prompt_cache_key + Session_id` (for example api.apikl.ai-style gateways).
- Use `OPENAICOMPAT_WIRE_API=responses` when HTTP `previous_response_id` or Responses-specific prompt-cache behavior is confirmed and stable.
- Leave the unselected mode unchanged unless a separate probe proves it also needs provider-specific handling.

---

## Anthropic-Compatible (`anthropiccompat`)

A generic passthrough provider for any endpoint speaking the Anthropic Messages API. Supports dual auth mode. Anthropic Messages API responses are automatically converted to OpenAI Chat Completions format (same transform as Azure Anthropic).

### Model aliases

| Cursor model picker | Sent upstream as | Response model |
|---|---|---|
| `compatible-claude-sonnet-4-6` | `claude-sonnet-4-6` | `cursorproxy/compatible-claude-sonnet-4-6` |
| `compatible-claude-opus-4-6` | `claude-opus-4-6` | `cursorproxy/compatible-claude-opus-4-6` |

### Auth modes

| `ANTHROPICCOMPAT_AUTH_MODE` | Header sent upstream |
|---|---|
| `api-key` (default) | `x-api-key: <key>` + `anthropic-version: 2023-06-01` |
| `bearer` | `Authorization: Bearer <key>` |

### Configuration

| Env Var | Purpose |
|---|---|
| `ANTHROPICCOMPAT_API_KEY` | API key |
| `UPSTREAM_ANTHROPICCOMPAT` | Base URL (default: `https://api.anthropic.com`) |
| `ANTHROPICCOMPAT_AUTH_MODE` | `api-key` (default) or `bearer` |
| `ANTHROPICCOMPAT_DEFAULT_MODEL` | Default model when client omits it |
| `ANTHROPICCOMPAT_THINKING_CACHE` | Set to `true` to enable Claude thinking block caching (opt-in) |

### Behavior summary

| Feature | Detail |
|---|---|
| **Reasoning bridge** | Not applied |
| **Thinking cache** | Off by default. Set `ANTHROPICCOMPAT_THINKING_CACHE=true` to enable. |
| **Vision bridge** | Not applied — upstream handles vision natively |
| **Body sanitization** | Anthropic whitelist applied (strips OpenAI-only fields like `stream_options`; remaps `instructions`→`system`, `reasoning_effort`→`output_config.effort`, `max_completion_tokens`→`max_tokens`). `AZURE_ANTHROPIC_*` env defaults are gated to `azureanthropic` only. |
| **Response mapping** | Anthropic Messages → OpenAI Chat Completions (same as Azure Anthropic) |
| **Auth header** | `x-api-key: <key>` (default) or `Authorization: Bearer <key>` |

---

## Summary Table

| Provider | Reasoning field | Stream update | Vision | Thinking injection |
|---|---|---|---|---|
| DeepSeek | `reasoning_content` (string) | Accumulate | Bridge | `{ type: "enabled" }` |
| Kimi | `reasoning_content` (string) | Accumulate | Native | K2.7: omit; K2.6: `{ type: "enabled", keep: "all" }`; K2.5: `{ type: "enabled" }` |
| MiniMax M3 | `reasoning_details` (object) | Replace | Native | `{ type: "adaptive" }` |
| MiniMax M2.x | `reasoning_details` (object) | Replace | Bridge | `reasoning_split: true` |
| MiMo | `reasoning_content` (string) | Accumulate | Mixed | `{ type: "enabled" }` |
| GLM | `reasoning_content` (string) | Accumulate | Bridge for `glm-5.2`; native for visual GLM allowlist | `{ type: "enabled", clear_thinking: false }` when omitted |
| Azure OpenAI | — | — | Native | — |
| Azure Anthropic | — | — | Native | — |
| Fireworks AI | `reasoning_content` (string) | Accumulate | Native | GLM 5.2: `reasoning_effort` resolved to `max` by default; otherwise none |
| OpenAI-Compatible | — | — | Native | None (passthrough). `WIRE_API=responses` enables `previous_response_id` chaining via `oairesp:` KV |
| Anthropic-Compatible | — | — | Native | None (passthrough; response mapped to OpenAI format) |
