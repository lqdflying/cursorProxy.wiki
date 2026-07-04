# Known Issues

This page tracks Cursor-side behavior that affects cursorProxy users. These issues happen before or around the client request, so cursorProxy cannot fully fix them on the server side.

## Issue 1 — `gpt-general` does not receive `apply_patch` tools

**Status:** Open — requires Cursor fix  
**Cursor bug:** <https://forum.cursor.com/t/gpt-5-5-byok-not-working/160004>

### Summary

When using the `gpt-general` alias, Cursor does not include the `apply_patch` tool in requests even if the underlying Azure deployment supports it. Cursor decides which tools to send before the request reaches cursorProxy, based on the client-facing model name.

| Model Cursor sees | `apply_patch` sent? | Notes |
|---|---|---|
| `cursorproxy/gpt-5.4` | Yes | Model name matches Cursor's GPT-5.x tool pattern. |
| `cursorproxy/gpt-general` | No | Alias does not match Cursor's GPT-5.x tool pattern. |

### Flow comparison

```mermaid
flowchart TD
    A1["Cursor sees cursorproxy/gpt-5.4"]
    A2["Cursor includes apply_patch"]
    A3["Request reaches cursorProxy with apply_patch"]
    A4["Azure can execute patch"]

    B1["Cursor sees cursorproxy/gpt-general"]
    B2["Cursor does not include apply_patch"]
    B3["Request reaches cursorProxy without apply_patch"]
    B4["Server cannot forward a tool the client did not send"]

    A1 --> A2 --> A3 --> A4
    B1 --> B2 --> B3 --> B4
```

### Why cursorProxy cannot fully fix it

| Possible server-side change | Problem |
|---|---|
| Return the real `gpt-5.x` model name for `gpt-general` | Cursor may route later requests away from the custom base URL and bypass the proxy. |
| Keep returning `gpt-general` | Cursor never activates the `apply_patch` tool. |
| Add `apply_patch` server-side | Cursor owns tool execution; the proxy cannot make Cursor run a tool it never sent. |

### Current workaround

Use `cursorproxy/gpt-5.4` directly when `apply_patch` is needed. Add it to `CURSORPROXY_MODELS` alongside `gpt-general`.

> [!WARNING]
> This workaround may change if Cursor updates its GPT-5.x routing behavior. `gpt-general` remains the safer alias for image-bearing Azure OpenAI requests.

## Issue 2 — image attachments fail for direct `gpt-5.x` model names

**Status:** Open — confirmed by Cursor staff, no ETA

**Cursor bug:** <https://forum.cursor.com/t/bug-images-vision-completely-broken-with-openai-byok-custom-endpoint-override-unauthorized-error/158460>

**Older duplicate:** <https://forum.cursor.com/t/images-break-custom-openai-endpoint-config/116176>

### Summary

When a model name matches Cursor's GPT-5.x pattern, such as `gpt-5.4` or `gpt-5.5`, image requests can trigger Cursor's OpenAI BYOK validation before cursorProxy receives the request. Cursor calls `api.openai.com/v1/models` with `CURSORPROXY_API_KEY`, which is not a real OpenAI API key, so the request fails with 401.

`gpt-general` is not affected because its alias name does not trigger that validation path.

### Trade-off

| Model | `apply_patch` tool | Vision / image attachments |
|---|---|---|
| `gpt-general` alias | Not sent | Works |
| `gpt-5.4` named directly | Sent | Broken for image requests |

### What happens with direct `gpt-5.x` image requests

```mermaid
sequenceDiagram
    participant User as User
    participant Cursor as Cursor IDE
    participant OpenAI as api.openai.com
    participant Proxy as cursorProxy

    User->>Cursor: Attach image and select gpt-5.x model
    Cursor->>OpenAI: GET /v1/models with CURSORPROXY_API_KEY
    OpenAI-->>Cursor: 401 Unauthorized
    Cursor-->>User: Unauthorized OpenAI API key error
    Note over Proxy: cursorProxy receives no request
```

### Which models are affected

| Model family | Image behavior |
|---|---|
| DeepSeek, MiniMax M2.x, MiMo text-only, GLM-5.2 | Not affected by this Cursor GPT validation path; cursorProxy vision bridge can run. |
| Kimi, MiniMax M3, MiMo multimodal, visual GLM | Not affected; images can be forwarded natively. |
| Azure Anthropic / Claude | Not affected; uses a separate Anthropic path. |
| `gpt-general` alias | Not affected; images reach Azure OpenAI through cursorProxy. |
| Direct `gpt-5.x` model names | Affected; Cursor can abort before cursorProxy is reached. |

### Current workaround

Use `gpt-general` for image-bearing Azure OpenAI requests. The alias resolves to your configured Azure deployment while avoiding Cursor's GPT-5.x image-validation path.

If you need `apply_patch`, use `gpt-5.4` directly for non-image tasks and switch back to `gpt-general` when images are needed.

## Related links

- [OpenAI BYOK chat with image throws error](https://forum.cursor.com/t/openai-byok-chat-with-image-throws-the-error/157088)
- [Advanced Usage](Advanced-Usage-for-CursorProxy)
- [Azure](Azure)
