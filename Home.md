# cursorProxy — Multi-Provider Reasoning & Vision Proxy

A lightweight proxy for **DeepSeek**, **Kimi**, **MiniMax**, **Xiaomi MiMo**, **GLM / ZHIPU AI**, **Fireworks AI**, and **Azure Foundry** APIs, deployable on Vercel, Docker, and EdgeOne Pages.

**Reasoning bridge:** For DeepSeek, Kimi, MiMo, and GLM, it **caches `reasoning_content` by conversation position and injects it back into subsequent requests**. Kimi K2.7 Code (`kimi-k2.7-code`) always requires this round-trip for multi-turn and tool loops; the proxy also sanitizes K2.x requests (sampling params, `tool_choice`, `thinking`) in shared `lib/` code used by Vercel, EdgeOne, and Docker. For MiniMax, it enables `reasoning_split` and bridges `reasoning_details` the same way.

**Azure Responses chaining:** For Azure OpenAI (`gpt-*` / `o*`), the proxy caches Azure response IDs in KV and chains subsequent turns via `previous_response_id` so Azure replays prior reasoning server-side instead of forcing the proxy to resend the full conversation.

**Claude adaptive-thinking cache:** For Azure Anthropic, the proxy extracts `thinking` / `redacted_thinking` blocks from Claude responses, caches them under a typed-canonical key (`claude_thinking:asst:<hash>`), and re-injects them into prior assistant messages on the next turn so Claude doesn't re-reason from scratch.

**Vision bridge:** When you paste screenshots into Cursor chat, DeepSeek, MiniMax M2.x, MiMo text-only models, and GLM-5.2 cannot accept inline images directly. The proxy **automatically converts images to text descriptions** via a vision API (MiniMax VL-01 by default) and injects the descriptions into the message before forwarding. MiniMax M3, MiMo multimodal models, and allowlisted visual GLM models are natively multimodal and skip conversion.

**Format adapters:** Cursor speaks OpenAI Chat Completions everywhere. The proxy translates request bodies and SSE streams to/from Azure OpenAI Responses and Azure Anthropic Messages.

**Upgrade note:** The default entry is now **`/v1`** with **model-based upstream routing** and **server-side provider keys**. Cursor should use **`CURSORPROXY_API_KEY`** as the API key field; legacy path prefixes (`/deepseek/v1`, etc.) remain supported.

---

## Why

DeepSeek's, Kimi's, MiMo's, and GLM's reasoning models return a `reasoning_content` field alongside `content` in each response. MiniMax can embed thinking in `<think>` tags, but the proxy forces `reasoning_split: true` so MiniMax returns separate `reasoning_details` instead. On the next turn, the provider needs that reasoning passed back inside the assistant message. If you don't, providers such as DeepSeek, Kimi, or GLM can reject the request:

```
{"error": {"message": "The reasoning_content in the thinking mode must be passed back to the API."}}
```

Clients like Cursor strip or ignore provider-specific reasoning fields, so they never send them back. This proxy:

1. **Injects** cached reasoning into assistant messages before forwarding to the provider
2. **Strips** reasoning fields from responses before returning them to Cursor
3. **Caches** provider-specific reasoning keyed by conversation position (SHA256 of all messages *before* the assistant reply)

## Vision Bridge

DeepSeek, MiniMax M2.x, MiMo text-only variants, and GLM-5.2 **chat completion APIs do not accept inline images**. When you paste a screenshot in Cursor, it is sent as a base64 `image_url` in the message content — these models cannot process it.

**MiniMax M3, MiMo multimodal models, Kimi, Azure models, and allowlisted visual GLM models are natively multimodal** and accept image content directly. The proxy automatically detects these cases and bypasses the vision bridge.

The proxy solves this by:

1. **Detecting** `image_url` content blocks in incoming messages
2. **Calling** a vision API to describe each image (MiniMax VL-01 by default)
3. **Replacing** the `image_url` with a text description before forwarding to the text model

**Example:**

```
Before (what the text model received):
  [text: "What does this show?"]
  [image_url: data:image/png;base64,...]

After (what it receives now):
  [text: "What does this show?"]
  [text: "[Image content: A solid yellow square with no patterns...]"]
```

> [!IMPORTANT]
> You **must** configure a vision API backend to use screenshots/images in Cursor chat. If no vision backend is configured and you paste an image, the proxy will still run but image descriptions will fail and be replaced with an error placeholder.

Choose one:

**Option A — MiniMax VL-01 (default, recommended):**
- Uses your existing **`MINIMAX_API_KEY`** — no extra account needed
- Set `VISION_API_PROVIDER=minimax_vl` (or leave it unset; this is the default)
- MiniMax Coding Plan key (`sk-cp-*`) works with this endpoint

**Option B — OpenAI Vision:**
- Requires a separate **`VISION_API_KEY`**
- Set `VISION_API_PROVIDER=openai` and `VISION_API_KEY=sk-...`
- Supports any OpenAI-compatible vision endpoint via `VISION_API_URL`

> [!NOTE]
> **Kimi, MiniMax M3, MiMo multimodal models, Azure Anthropic (Claude), and allowlisted visual GLM models are left untouched** — they support vision natively, so images pass through directly without conversion.
>
> **Azure OpenAI (`gpt-general` alias)** also supports vision natively and images reach the proxy without issue — the alias name does not match Cursor's `gpt-5.x` validation pattern.
>
> **Azure OpenAI (`gpt-5.x` named directly, e.g. `gpt-5.4`, `gpt-5.5`)** is broken for images: Cursor's BYOK validation fires a hardcoded `GET api.openai.com/v1/models` check before sending the request, which returns 401 because `CURSORPROXY_API_KEY` is not a real OpenAI key. The proxy is never reached. Use `gpt-general` for image-bearing requests. See [[Known-Issues]] for details.

## Why conversation-position hashing?

Cursor may send assistant message `content` as a structured array `[{"type":"text","text":"..."}]` instead of a plain string. A content-hash cache would never match. The conversation prefix (all messages before the assistant reply) is identical on both sides regardless of content format, so position-based hashing is robust.

---

## Wiki Pages

- [[Deployment]] — Deploy to Vercel, Docker, EdgeOne Pages, or self-hosted with Nginx
- [[Configuration]] — Environment variables, API keys, and Cursor setup
- [[Architecture]] — How the proxy works, request flow, and TLS
- [Advanced Usage](Advanced-Usage-for-CursorProxy) — OAI VSCode Plugin and other OpenAI-compatible clients
- [[Development]] — Contributing, adding providers, and code style
