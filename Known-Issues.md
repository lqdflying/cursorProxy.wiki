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
| DeepSeek V4 Pro, MiniMax M2.x, MiMo text-only, GLM-5.3 | Not affected by this Cursor GPT validation path; cursorProxy vision bridge can run. |
| Kimi, MiniMax M3, MiMo multimodal, visual GLM | Not affected; images can be forwarded natively. |
| Azure Anthropic / Claude | Not affected; uses a separate Anthropic path. |
| `gpt-general` alias | Not affected; images reach Azure OpenAI through cursorProxy. |
| Direct `gpt-5.x` model names | Affected; Cursor can abort before cursorProxy is reached. |

### Current workaround

Use `gpt-general` for image-bearing Azure OpenAI requests. The alias resolves to your configured Azure deployment while avoiding Cursor's GPT-5.x image-validation path.

If you need `apply_patch`, use `gpt-5.4` directly for non-image tasks and switch back to `gpt-general` when images are needed.

## Issue 3 — a subagent can appear complete before its requested report exists

**Status:** Partially mitigated — Cursor owns the subagent process and UI state

### Summary

A successful `Task` or `Subagent` tool call means the parent model turn supplied complete launch arguments and Cursor accepted the launch. It does not prove that every later child model request completed or that the child produced its requested final report.

A child can run several model turns after launch. A later request can stop because of provider rate limits, an invalid or interrupted response stream, a client cancellation, or an unfinished tool call. Cursor owns the child process lifecycle and the status shown in its UI; cursorProxy cannot set that final process status.

### What cursorProxy now guarantees

- An initial HTTP `429` from an OpenAI-compatible provider receives one bounded, abortable retry before the failure is returned to Cursor.
- If the retry is exhausted, the upstream `429` body and safe rate-limit headers are preserved.
- A streamed tool turn receives `finish_reason:"tool_calls"` only when every started tool has complete, valid final arguments and the upstream response completed successfully.
- Rate limits and abnormal streams are classified explicitly as `rate_limited`, `incomplete_tool_call`, `pipeline_error`, `read_error`, `write_error`, `timeout`, `unexpected_eof`, or `cancelled`.
- Abnormal turns do not write a replayable Responses ID to the cache.

> [!IMPORTANT]
> These guarantees make a failed child model request observable and prevent cursorProxy from sending a false normal tool-call terminal. They cannot force Cursor to relabel, resume, or retry the overall subagent process.

### How to investigate

Treat the parent launch and the child's later work as separate stages:

1. Confirm the parent launch has matching `OAI_TOOL_CALL_START` and `OAI_TOOL_CALL_DONE` lines for `Task` or `Subagent`.
2. Inspect each later child request's `OAI_STREAM_LIFECYCLE` line. Only `terminal: completed` proves that model request completed normally.
3. Confirm the requested final synthesis appears in Cursor. A completed launch and completed intermediate tool turns do not substitute for the final report.

Rate-limit recovery starts with `UPSTREAM_RATE_LIMIT_RETRY`. A successful second request emits `UPSTREAM_RATE_LIMIT_RECOVERED`; cancellation during the retry wait emits `UPSTREAM_RATE_LIMIT_ABORTED`; and a second HTTP `429` emits `UPSTREAM_RATE_LIMIT_EXHAUSTED`. An unfinished or malformed tool call emits `OAI_TOOL_CALL_INCOMPLETE` and ends with `terminal: incomplete_tool_call` instead of a normal tool finish.

### Operator actions

- Rerun the affected child task when the final synthesis is missing, even if Cursor displays the subagent as complete.
- Prefer independent or lower-concurrency reruns when several child agents hit the same provider rate limit.
- Check provider quota and rate-limit settings when `UPSTREAM_RATE_LIMIT_EXHAUSTED` repeats.
- Treat repeated `pipeline_error`, `read_error`, `write_error`, `timeout`, or `unexpected_eof` outcomes as transport or gateway incidents and investigate the upstream endpoint and client connection.

## Related links

- [OpenAI BYOK chat with image throws error](https://forum.cursor.com/t/openai-byok-chat-with-image-throws-the-error/157088)
- [Advanced Usage](Advanced-Usage-for-CursorProxy)
- [Azure](Azure)
