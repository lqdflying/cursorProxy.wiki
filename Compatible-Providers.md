# Compatible Providers

cursorProxy includes two generic "compatible" providers that let you route requests to **any** OpenAI- or Anthropic-protocol endpoint. `openaicompat` is a thin passthrough (Anthropic-flat tools are normalized to OpenAI `{type:"function", function:{...}}` shape); `anthropiccompat` applies the Anthropic body whitelist to strip OpenAI-only fields. Neither applies thinking injection or vision bridge — designed for maximum compatibility.

## OpenAI-Compatible (`openaicompat`)

Use this for any endpoint that speaks the OpenAI Chat Completions API.

### Setup

```bash
OPENAICOMPAT_API_KEY=sk-your-upstream-key
UPSTREAM_OPENAICOMPAT=https://api.openai.com
OPENAICOMPAT_DEFAULT_MODEL=gpt-5.5
```

### Usage in Cursor

1. Add `compatible-gpt-5.5` to `CURSORPROXY_MODELS` so it appears in model discovery.
2. In Cursor Settings > Models, select `compatible-gpt-5.5`.
3. The proxy strips the `compatible-` prefix and sends `gpt-5.5` upstream.

### Routing

Two routing modes are supported:

| Method | Example |
|---|---|
| **Model alias** (Cursor model picker) | Model: `compatible-gpt-5.5` via unified `/v1/chat/completions` |
| **URL path** (direct API) | `POST /openaicompat/v1/chat/completions` with any model name |

### Opt-in reasoning caching

If your upstream supports `reasoning_content` (e.g. a DeepSeek-compatible endpoint), enable the reasoning bridge:

```bash
OPENAICOMPAT_REASONING_CACHE=true
```

This re-injects `reasoning_content` into prior assistant turns on follow-up requests, same as the DeepSeek/Kimi providers. Only effective in the default Chat Completions wire mode; ignored when `OPENAICOMPAT_WIRE_API=responses` (Responses mode handles its own state via `previous_response_id` chaining).

### Chat Completions Cache Modes

Use these modes for raw Chat Completions gateways. Cursor keeps calling `/v1/chat/completions`, and the proxy keeps forwarding upstream to `/v1/chat/completions`.

> [!NOTE]
> In Chat mode, Cursor's native Responses `custom`/`apply_patch` tool is **dropped** because `apply_patch` is a Responses API built-in that Chat Completions models do not reliably invoke. Cursor falls back to its standard Chat-mode editing tools (`edit_file`, `search_replace`, `write`). If your upstream supports `/v1/responses` and you need native `apply_patch` behavior, use Responses mode instead.

| Mode | Env | Upstream path | Proxy request behavior | Proxy state | Usage handling | Best for |
|---|---|---|---|---|---|---|
| `passthrough` | `OPENAICOMPAT_WIRE_API=chat` | `/v1/chat/completions` | Keeps the Chat payload mostly unchanged | None | Provider response as-is | Standard OpenAI-compatible Chat gateways |
| `facade` | `OPENAICOMPAT_WIRE_API=chat` + `OPENAICOMPAT_CHAT_CACHE_MODE=facade` | `/v1/chat/completions` | Forces stream usage chunks when streaming | None | Normalizes cache-hit counters into `usage.prompt_tokens_details.cached_tokens` | Gateways with prompt-cache accounting but no remote state API |
| `remote` | `OPENAICOMPAT_WIRE_API=chat` + `OPENAICOMPAT_CHAT_CACHE_MODE=remote` | `/v1/chat/completions` | Preserves or injects `prompt_cache_key`; otherwise keeps full Chat messages | Remote provider owns mapping | Same as `facade` | SubAPI-like gateways that own state/cache mapping behind Chat Completions |

#### Facade Mode

Use this for raw Chat Completions gateways that expose cache-hit usage counters but do not support real `/v1/responses` continuation.

```bash
OPENAICOMPAT_WIRE_API=chat
OPENAICOMPAT_CHAT_CACHE_MODE=facade
UPSTREAM_OPENAICOMPAT=https://your-gateway.example/v1
OPENAICOMPAT_API_KEY=sk-...
```

When enabled, the proxy:

1. **Keeps raw Chat wire format:** no `messages` → `input` conversion, no `previous_response_id`, no KV response-ID chain, and no message trimming.
2. **Forces stream usage upstream:** streaming requests get `stream_options.include_usage=true` so cache-hit usage chunks can be observed.
3. **Normalizes cache-hit usage:** provider-specific counters such as `usage.cached_tokens`, `usage.prompt_cache_hit_tokens`, `usage.input_tokens_details.cached_tokens`, `choices[].usage.cached_tokens`, or `timings.cache_n` are exposed as `usage.prompt_tokens_details.cached_tokens`.

This mode is accounting/visibility only. It does not create cache hits by itself; the upstream gateway must implement its own prompt cache behavior.

#### Remote Mode

Use this for SubAPI-like raw Chat Completions gateways that own conversation/cache mapping internally and need a stable correlation hint from cursorProxy.

```bash
OPENAICOMPAT_WIRE_API=chat
OPENAICOMPAT_CHAT_CACHE_MODE=remote
UPSTREAM_OPENAICOMPAT=https://your-subapi-gateway.example/v1
OPENAICOMPAT_API_KEY=sk-...
```

When enabled, the proxy:

1. **Keeps raw Chat wire format:** no `messages` → `input` conversion, no `previous_response_id`, no KV response-ID chain, and no message trimming.
2. **Preserves or injects `prompt_cache_key`:** explicit client keys win; otherwise cursorProxy derives a stable `remote_*` key from `session_id`, then `conversation_id`, then a stable request seed.
3. **Uses facade usage handling:** streaming requests get `stream_options.include_usage=true`, and provider cache-hit counters are normalized into `usage.prompt_tokens_details.cached_tokens`.

This mode does not guarantee cache hits by itself. The upstream gateway must understand `prompt_cache_key` and own the state/cache mapping.

For a remote gateway that should fully own OpenAI-compatible state, use this combination:

```bash
OPENAICOMPAT_WIRE_API=chat
OPENAICOMPAT_CHAT_CACHE_MODE=remote
OPENAICOMPAT_REASONING_CACHE=false
```

`OPENAICOMPAT_REASONING_CACHE` is off by default, so omitting it is equivalent to `false`. With this setup cursorProxy only forwards full Chat messages and supplies the stable `prompt_cache_key` hint; it does not cache/re-inject reasoning, does not use `previous_response_id`, and does not write `oairesp:` state.

### Safe Dual Cache Configuration

You may set both cache-mode env vars in one deployment and switch only `OPENAICOMPAT_WIRE_API`:

```bash
OPENAICOMPAT_CHAT_CACHE_MODE=facade
OPENAICOMPAT_CACHE_HIT_MODE=sub2api

# Use raw Chat Completions facade:
OPENAICOMPAT_WIRE_API=chat
OPENAICOMPAT_CHAT_CACHE_MODE=facade

# Or use raw Chat Completions remote state hints:
OPENAICOMPAT_WIRE_API=chat
OPENAICOMPAT_CHAT_CACHE_MODE=remote

# Or use Responses/sub2api chaining:
OPENAICOMPAT_WIRE_API=responses
```

The code gates each mode by wire API. `OPENAICOMPAT_CHAT_CACHE_MODE=facade` and `OPENAICOMPAT_CHAT_CACHE_MODE=remote` are ignored in Responses mode, and `OPENAICOMPAT_CACHE_HIT_MODE=sub2api` is ignored in Chat mode.

> [!IMPORTANT]
> **Choose the model alias to match your wire mode.**
> - Use **`cursorproxy/cursor-openai-5.5`** for **`OPENAICOMPAT_WIRE_API=chat`** (Chat Completions). The alias avoids the `gpt-` prefix, so Cursor does not classify it as an OpenAI GPT-5.x model and does not send Responses-native tools such as `apply_patch`.
> - Use **`cursorproxy/compatible-gpt-5.5`** for **`OPENAICOMPAT_WIRE_API=responses`** (Responses API). The `gpt-` prefix tells Cursor this is an OpenAI GPT-5.x model, so it sends the native `apply_patch` tool and the Responses API can handle it.
> Both aliases route to the same `openaicompat` provider and forward `gpt-5.5` upstream; only the client-facing tool surface differs.

### Responses API Mode

> [!IMPORTANT]
> This is **server-side conversation-state chaining** via the OpenAI Responses API (`previous_response_id`), **not** `OPENAICOMPAT_REASONING_CACHE` and **not** `prompt_cache_key` hints. It is functionally equivalent to the Azure OpenAI Responses bridge — see [Azure — Server-Side Conversation State](https://github.com/lqdflying/cursorProxy/wiki/Azure#server-side-conversation-state-previous_response_id-chaining).

```bash
OPENAICOMPAT_WIRE_API=responses
OPENAICOMPAT_CACHE_HIT_MODE=sub2api             # optional: sub2api-style cache hints
OPENAICOMPAT_CHAT_CACHE_MODE=facade             # optional; ignored while WIRE_API=responses
UPSTREAM_OPENAICOMPAT=https://api.openai.com   # or any Responses-API-compatible endpoint
OPENAICOMPAT_API_KEY=sk-...
OPENAICOMPAT_REASONING_EFFORT=xhigh            # optional: force reasoning effort
```

When enabled, Cursor keeps calling `/v1/chat/completions` as usual, while the proxy:

1. **Remaps** the upstream URL to `/v1/responses` (only `chat/completions`; `/models`, `/embeddings`, and other paths pass through unchanged).
2. **Converts** the inbound Chat Completions `messages` array to a Responses `input` array (including assistant `tool_calls` → `function_call` items and `role: "tool"` → `function_call_output` items). Native `input` arrays pass through as-is.
3. **Chains** via `previous_response_id`: the response ID from each turn is persisted to KV under the `oairesp:` namespace; the next turn (same conversation) is trimmed to only the new items and the cached ID is replayed upstream so the model reuses server-side context.
4. **Maps** the upstream Responses output/SSE back to Chat Completions format for the client.

**Payload shape:** OpenAI-compatible Responses mode preserves official Responses `EasyInputMessage` string content, for example `{role:"user", content:"hello"}`. It intentionally does **not** apply Azure's strict string-to-`input_text` content normalization, because some compatible gateways accept string content but fail or time out on Azure-style `content:[{type:"input_text", text:"..."}]` blocks. If Cursor sends an already-structured content array containing `{type:"text", text:"..."}`, cursorProxy rewrites only that part type to Responses-legal `input_text` / `output_text` before forwarding.

**Reasoning effort:** `OPENAICOMPAT_REASONING_EFFORT` is optional for both Chat and Responses wire modes. Allowed values are `none`, `minimal`, `low`, `medium`, `high`, and `xhigh`; when set, it overrides client-sent effort. Chat mode forwards flat `reasoning_effort`; Responses mode forwards nested `reasoning.effort`. Invalid values are ignored with a one-time `OPENAICOMPAT_REASONING_EFFORT_INVALID` log. Azure effort env vars do not affect `openaicompat`, and this env var does not affect Azure.

**sub2api cache-hit mode:** `OPENAICOMPAT_CACHE_HIT_MODE=sub2api` is optional and Responses-mode-only. It preserves explicit client `prompt_cache_key`; when missing, it injects a deterministic `compat_cc_<hash>` key for GPT-5/Codex-like models. It also scopes `oairesp:` response-ID chaining by `session_id`, then `conversation_id`, then `prompt_cache_key`, then a content-derived `compat_cs_<hash>` seed. Stale `previous_response_id` errors delete the old KV entry and retry stateless so the successful retry can refresh the chain. Unsupported HTTP `previous_response_id` gateways are suppressed for `KV_TTL_SECONDS`.

**Cached-token usage:** Responses usage is mapped back to Chat Completions usage, including `input_tokens_details.cached_tokens` as `usage.prompt_tokens_details.cached_tokens`. For streams, the final usage chunk is emitted only when the client requested `stream_options.include_usage`.

**Tool compatibility retry:** Cursor may send many Chat Completions function tools plus a native Responses `custom` `apply_patch` tool. Some compatible gateways accept each shape alone but return `502` when both are mixed. If the first upstream call fails with a 5xx, cursorProxy retries once with the native `custom`/`apply_patch` tool omitted and logs `OAI_TOOL_FALLBACK_RETRY`. Existing function tools are preserved; the retry is a compatibility degradation path for gateways that reject the richer mixed Responses tool set.

**Cursor Subagent compatibility:** Some Responses-mode upstreams can emit a Cursor `Subagent` tool call with cloud-only arguments such as `cloud_base_branch`, `environment`, or `file_attachments`. Local Cursor sessions can reject those arguments with `Couldn't start`. In openaicompat Responses streaming mode, cursorProxy buffers only `Subagent` argument deltas, strips those cloud-only keys at the final arguments event, emits the sanitized Chat Completions tool-call arguments, and logs `OAI_SUBAGENT_ARGS_SANITIZED`. Other tools and other Subagent arguments are left intact.

**State compatibility retry:** Some gateways support POST `/v1/responses` but reject HTTP `previous_response_id`, returning errors such as `previous_response_id is only supported on Responses WebSocket v2` or `unsupported parameter`. cursorProxy retries once stateless with the full input array, logs `OAI_PREV_RESP_UNSUPPORTED_RETRY`, disables the response-ID write for that retry, and marks the upstream/model/user scope stateless-only for `KV_TTL_SECONDS` (`OAI_PREV_RESP_UNSUPPORTED_SKIP`). Stale IDs that return `previous_response_not_found` are retried stateless too, but the stale KV key is deleted and the retry response can refresh the chain.

**Requirements:**

- A configured KV backend (`REDIS_URL`, `KV_URL`+`KV_TOKEN`, or EdgeOne KV binding). Without KV the proxy still routes to `/v1/responses` but every turn is stateless (full input array, no chaining).
- The upstream must actually implement `/v1/responses` with `store: true` and `previous_response_id`. A plain OpenAI-compatible Chat Completions endpoint will 404.

**Lifecycle (per conversation):**

| Turn | KV read key | Upstream request | KV write key |
|---|---|---|---|
| 1st turn | (none) | full `input` + `store: true` | `oairesp:conv:<hash(all items)>` = `resp_id_1` |
| 2nd turn | `oairesp:conv:<hash(items before last assistant)>` | trimmed `input` + `previous_response_id: resp_id_1` | `oairesp:conv:<hash(all items)>` = `resp_id_2` |

**Privacy opt-out:** an explicit `store: false` from the client is honored — no KV lookup, no `previous_response_id`, no KV write. `store: false` + `background: true` is rejected with `400 store_background_conflict` (background responses require stored state to resume).

**Cache scope:** default keys are scoped by `openaicompat:v1:<normalized upstream base URL>:<resolved model>:<user hash>` so different upstream endpoints, models, and users never collide. In `OPENAICOMPAT_CACHE_HIT_MODE=sub2api`, the scope becomes `openaicompat:v1:sub2api:<normalized upstream base URL>:<resolved model>:<session anchor>:<user hash>`. The normalized base URL keeps the origin + path (with trailing slashes and `/v1` stripped), so path-based gateways (`https://gw/tenantA/v1` vs `https://gw/tenantB/v1`) get distinct buckets.

> [!CAUTION]
> The KV prefix is `oairesp:` — distinct from Azure's `azresp:`. The two providers never share response IDs even when they share a KV backend.

---

## Anthropic-Compatible (`anthropiccompat`)

Use this for any endpoint that speaks the Anthropic Messages API.

### Setup

```bash
ANTHROPICCOMPAT_API_KEY=sk-ant-your-key
UPSTREAM_ANTHROPICCOMPAT=https://api.anthropic.com
ANTHROPICCOMPAT_DEFAULT_MODEL=claude-sonnet-4-6
```

### Auth modes

The Anthropic-compatible provider supports two authentication modes:

| `ANTHROPICCOMPAT_AUTH_MODE` | Header sent upstream |
|---|---|
| `api-key` (default) | `x-api-key: <key>` + `anthropic-version: 2023-06-01` |
| `bearer` | `Authorization: Bearer <key>` |

Use `bearer` when your Anthropic-compatible endpoint (e.g. a custom gateway) expects `Authorization: Bearer` instead of `x-api-key`.

### Usage in Cursor

1. Add `compatible-claude-sonnet-4-6` and/or `compatible-claude-opus-4-6` to `CURSORPROXY_MODELS`.
2. In Cursor Settings > Models, select the desired compatible model.
3. The proxy strips the `compatible-` prefix and sends e.g. `claude-sonnet-4-6` upstream.

### Response mapping

Anthropic Messages API responses are automatically converted to OpenAI Chat Completions format (same transform used for Azure Anthropic). This includes:

- Non-streaming: `mapAnthropicResponseToOpenAI()`
- Streaming: `mapAnthropicSSEToOpenAI()` with named event suppression

### Opt-in Claude thinking cache

If your upstream is a real Anthropic endpoint (or compatible), enable Claude thinking block caching:

```bash
ANTHROPICCOMPAT_THINKING_CACHE=true
```

This caches and re-injects thinking/signature blocks into prior assistant messages, avoiding redundant re-reasoning.

---

## Model aliases

| Cursor model picker | Provider | Sent upstream as |
|---|---|---|
| `compatible-gpt-5.5` | `openaicompat` | `gpt-5.5` |
| `cursor-openai-5.5` | `openaicompat` | `gpt-5.5` |
| `compatible-claude-sonnet-4-6` | `anthropiccompat` | `claude-sonnet-4-6` |
| `compatible-claude-opus-4-6` | `anthropiccompat` | `claude-opus-4-6` |

`cursor-openai-5.5` is useful when you want `openaicompat` routing but do not want Cursor to send Responses-native tools such as `apply_patch`. Because the alias does not start with `gpt-`, Cursor treats it as a generic OpenAI-compatible model and uses standard Chat Completions editing tools instead.

To add custom aliases, edit `COMPATIBLE_MODEL_ALIASES` in `lib/models.js`.

---

## Environment variables reference

| Env Var | Provider | Purpose |
|---|---|---|
| `OPENAICOMPAT_API_KEY` | `openaicompat` | API key (sent as `Authorization: Bearer`) |
| `UPSTREAM_OPENAICOMPAT` | `openaicompat` | Base URL (default: `https://api.openai.com`) |
| `OPENAICOMPAT_DEFAULT_MODEL` | `openaicompat` | Default model when client omits it |
| `OPENAICOMPAT_REASONING_CACHE` | `openaicompat` | `true` to enable reasoning bridge (default: off; chat mode only). Keep unset/false when `OPENAICOMPAT_CHAT_CACHE_MODE=remote` should let the upstream fully own state |
| `OPENAICOMPAT_WIRE_API` | `openaicompat` | `chat` (default) or `responses` — selects wire format + chaining |
| `OPENAICOMPAT_CHAT_CACHE_MODE` | `openaicompat` | `passthrough`, `facade`, or `remote`; Chat mode only — `facade` normalizes raw Chat cache-hit usage, while `remote` also injects a stable `prompt_cache_key` for upstream-owned state/cache mapping |
| `OPENAICOMPAT_CACHE_HIT_MODE` | `openaicompat` | `default` or `sub2api`; Responses mode only — adds prompt cache keys, session anchors, stale-ID cleanup, and unsupported-scope TTLs |
| `OPENAICOMPAT_REASONING_EFFORT` | `openaicompat` | Chat and Responses modes — Chat forwards flat `reasoning_effort`; Responses forwards nested `reasoning.effort` |
| `ANTHROPICCOMPAT_API_KEY` | `anthropiccompat` | API key |
| `UPSTREAM_ANTHROPICCOMPAT` | `anthropiccompat` | Base URL (default: `https://api.anthropic.com`) |
| `ANTHROPICCOMPAT_AUTH_MODE` | `anthropiccompat` | `api-key` (default) or `bearer` |
| `ANTHROPICCOMPAT_DEFAULT_MODEL` | `anthropiccompat` | Default model when client omits it |
| `ANTHROPICCOMPAT_THINKING_CACHE` | `anthropiccompat` | `true` to enable Claude thinking cache (default: off) |
