# Azure Foundry Configuration

Azure Foundry integrates via two separate APIs: Azure OpenAI (Responses API) and Azure Anthropic (Messages API).

---

## Required Environment Variables

```env
AZURE_FOUNDRY_API_KEY=xxxxxxxx
AZURE_FOUNDRY_RESOURCE=your-foundry-resource
```

Default URLs (when no endpoint override is set):

| Provider | Default URL |
|---|---|
| Azure OpenAI | `https://{resource}.cognitiveservices.azure.com/openai/responses?api-version={version}` |
| Azure Anthropic | `https://{resource}.services.ai.azure.com/anthropic/v1/messages` |

Override with `AZURE_OPENAI_ENDPOINT` / `AZURE_ANTHROPIC_ENDPOINT` if needed.

---

## Azure OpenAI (`gpt-*`, `o*`)

### How It Works

1. Client sends an OpenAI Chat Completions request with `model: "cursorproxy/gpt-5.5"`
2. Proxy strips the `cursorproxy/` prefix, remaps the body to Responses API format
3. Forwards to `https://{resource}.cognitiveservices.azure.com/openai/responses`
4. Maps the Responses API output back to Chat Completions format for Cursor

### Server-Side Conversation State

Instead of resending the full conversation on every turn, the proxy chains conversations via `previous_response_id`:

```
Turn 1: full input sent → Azure returns resp_abc → cached in KV
Turn 2: only new messages sent + previous_response_id=resp_abc → Azure replays state
```

The proxy caches response IDs in KV (`azresp:conv:` keys, TTL 2h). On KV miss, the proxy falls back to stateless mode (full input forwarded).

### Reasoning Effort

`AZURE_OPENAI_REASONING_EFFORT` forces the reasoning effort for all Azure OpenAI reasoning models. Allowed values:

| Value | Description |
|---|---|
| `none` | No reasoning |
| `minimal` | Minimal reasoning |
| `low` | Low reasoning depth |
| `medium` | Default for most models |
| `high` | High reasoning depth |
| `xhigh` | Maximum reasoning (model support varies) |

The proxy maps the flat `reasoning_effort` parameter to the nested `reasoning.effort` that Responses API expects.

---

## `cursorproxy/gpt-general` Alias

A fixed public alias that routes to a configurable real deployment:

```env
AZURE_OPENAI_GENERAL_ALIAS_TARGET=gpt-5.5-mini
AZURE_OPENAI_GENERAL_REASONING_EFFORT=medium
CURSORPROXY_MODELS=MiniMax-M3,gpt-general
```

**How it works:**

1. Client sends `model: "cursorproxy/gpt-general"` (or bare `gpt-general`)
2. Proxy resolves to the deployment in `AZURE_OPENAI_GENERAL_ALIAS_TARGET`
3. Rewrites `parsedBody.model` to the resolved deployment before forwarding
4. Every response chunk's `model` field is rewritten back to `cursorproxy/gpt-general`

**Reasoning effort precedence (alias only):**

1. `AZURE_OPENAI_GENERAL_REASONING_EFFORT` — alias-specific
2. `AZURE_OPENAI_REASONING_EFFORT` — global
3. Whatever the client sent

**Diagnostics:**

```text
[cursorProxy:proxy] AZURE_ALIAS_RESOLVED alias: gpt-general target: gpt-5.5-mini
[cursorProxy:azure-openai] REASONING_EFFORT effort: medium source: alias alias: gpt-general
```

> [!NOTE]
> Cursor decides which tools to attach based on the **client-facing** model id:
>
> | Model id | `apply_patch` | Vision |
> |---|---|---|
> | `gpt-general` (alias) | Not sent | Works |
> | `gpt-5.4` (direct) | Sent | Broken (BYOK) |
>
> `gpt-5.5` named directly no longer routes through custom base URLs (intercepted by Cursor since ~May 2025). For `apply_patch`, use `cursorproxy/gpt-5.4`. For images, use `cursorproxy/gpt-general`. See [[Known-Issues]].

---

## Azure Anthropic (`claude*`)

### How It Works

1. Client sends an OpenAI Chat Completions request with `model: "cursorproxy/claude-sonnet-4-6"`
2. Proxy remaps `chat/completions` → `messages`, converts to Anthropic Messages format
3. Forwards to `https://{resource}.services.ai.azure.com/anthropic/v1/messages`
4. Maps the SSE stream back to Chat Completions format for Cursor

### Claude Adaptive Thinking Cache

Claude's `thinking: { type: "adaptive" }` produces thinking blocks. Without caching, Claude re-reasons from scratch on every turn. The proxy:

1. **Extracts** `thinking` / `redacted_thinking` blocks from responses
2. **Caches** them in KV under `claude_thinking:asst:<hash>` keys
3. **Re-injects** into prior assistant messages on subsequent turns

### Effort Control

| Variable | Values | Description |
|---|---|---|
| `AZURE_ANTHROPIC_THINKING` | `adaptive`, `disabled` | Default thinking mode when request omits it |
| `AZURE_ANTHROPIC_EFFORT` | `low`, `medium`, `high`, `max` | Default Claude effort when request omits it |

The proxy maps `reasoning_effort` → `output_config.effort` before forwarding.

---

## Azure Foundry Kimi

Route Kimi models through Azure Foundry by using the `kimi` provider with Azure credentials:

```env
UPSTREAM_KIMI=https://<resource>.services.ai.azure.com/openai
KIMI_API_KEY=<your-azure-foundry-key>
CURSORPROXY_MODELS=Kimi-K2.6
```

> [!IMPORTANT]
> Do **not** include a trailing `/v1/` in `UPSTREAM_KIMI`. The proxy appends `/v1/chat/completions` itself. Setting the full `/openai/v1/` base causes `404 Resource not found` (duplicated `/v1` path).

The proxy isolates outgoing headers for Azure Foundry Kimi so EdgeOne/CDN/Cookie headers are not forwarded upstream. If you see HTTP `431`, verify `UPSTREAM_REQUEST_DUMP` shows only minimal upstream headers.

---

## Content Filter Diagnostics

If Azure OpenAI returns HTTP 200 but with no useful content, the Azure AI Foundry content filter likely terminated the response:

```text
[cursorProxy:proxy] AZURE_RESPONSE_INCOMPLETE status: incomplete error: (none) incomplete: content_filter
[cursorProxy:proxy] AZURE_STREAM_SUMMARY reason: response.incomplete content: 49 refusal: 0
```

This is an Azure decision — not a proxy routing, auth, or schema bug.

> [!NOTE]
> Incomplete responses are **not cached**, so a content-filter-blocked response is never reused through `previous_response_id`.

**Troubleshooting:**

- Use a relaxed custom content filter attached to your deployment
- Use the least-blocking harm-category settings your tenant allows
- Set Prompt Shields to annotate-only (if permitted)