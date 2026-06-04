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
| **Vision support** | Natively vision-capable — images forwarded as-is |
| **Placeholder on KV miss** | `"(prior reasoning unavailable)"` |
| **Default model** | `kimi-latest` |
| **Upstream docs** | [Moonshot API](https://platform.moonshot.ai) |

> [!NOTE]
> **Azure Foundry Kimi** routes through the `kimi` provider. Set `KIMI_API_KEY` to your Azure Foundry key and `UPSTREAM_KIMI` to your Azure endpoint without the trailing `/v1/`. See [[Azure]] for configuration details.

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

## Azure Foundry

Azure providers use format adapters and server-side state rather than proxy-level reasoning injection.

| Provider | API | Auth header | Reasoning caching |
|---|---|---|---|
| Azure OpenAI (`gpt-*`, `o*`) | Responses API | `api-key` | `previous_response_id` via KV |
| Azure Anthropic (`claude*`) | Messages API | `x-api-key` | `claude_thinking:asst:` KV keys |

See [[Azure]] for detailed Azure configuration, alias setup, and troubleshooting.

---

## Summary Table

| Provider | Reasoning field | Stream update | Vision | Thinking injection |
|---|---|---|---|---|
| DeepSeek | `reasoning_content` (string) | Accumulate | Bridge | `{ type: "enabled" }` |
| Kimi | `reasoning_content` (string) | Accumulate | Native | — |
| MiniMax M3 | `reasoning_details` (object) | Replace | Native | `{ type: "adaptive" }` |
| MiniMax M2.x | `reasoning_details` (object) | Replace | Bridge | `reasoning_split: true` |
| MiMo | `reasoning_content` (string) | Accumulate | Mixed | `{ type: "enabled" }` |
| Azure OpenAI | — | — | Native | — |
| Azure Anthropic | — | — | Native | — |