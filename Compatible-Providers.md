# Compatible Providers

cursorProxy includes two generic compatible providers:

| Provider | Use it for | Upstream protocol |
|---|---|---|
| `openaicompat` | OpenAI-compatible gateways and model hosts | OpenAI Chat Completions by default; optional Responses mode |
| `anthropiccompat` | Anthropic-compatible gateways and model hosts | Anthropic Messages API |

These providers require an upstream that implements the selected API and exposes the requested model. Native OpenAI GPT-6 adjustments are endpoint-scoped; new Claude IDs use their documented Messages contract.

## OpenAI-compatible (`openaicompat`)

Use this for an upstream endpoint that supports OpenAI Chat Completions, or for a Responses-compatible endpoint when you enable Responses mode.

### Basic setup

```bash
OPENAICOMPAT_API_KEY=sk-your-upstream-key
UPSTREAM_OPENAICOMPAT=https://api.example.com
OPENAICOMPAT_DEFAULT_MODEL=gpt-6.1-sol
```

### Usage in Cursor

1. Add `compatible-gpt-6.1-sol`, `compatible-gpt-6-astra`, or `compatible-gpt-6-luna` to `CURSORPROXY_MODELS` and select Responses mode for coding/tools.
2. In Cursor Settings > Models, select the alias.
3. Cursor sends requests to cursorProxy, and cursorProxy forwards the upstream model name.

| Cursor model picker | Sent upstream as | Best fit |
|---|---|---|
| `compatible-gpt-6.1-sol` | `gpt-6.1-sol` | Recommended coding setup: Responses mode. |
| `compatible-gpt-6-astra` | `gpt-6-astra` | Responses mode for tools. |
| `compatible-gpt-6-luna` | `gpt-6-luna` | Responses mode for reasoning with tools. |
| `compatible-gpt-5.6` | `gpt-5.6-sol` | Existing alias, unchanged target. |
| `compatible-gpt-5.5` | `gpt-5.5` | Legacy Responses-mode alias for existing deployments. |
| `cursor-openai-5.5` | `gpt-5.5` | Chat Completions mode, where you want Cursor to use generic OpenAI-compatible tools. |

> [!IMPORTANT]
> Choose the alias to match your wire mode. Use the GPT-6 aliases with Responses for coding/tools. Existing `compatible-gpt-5.6` deployments can also receive Responses-native tools from Cursor. `cursor-openai-5.5` remains available for existing Chat gateways.
>
> `compatible-gpt-5.6` is a cursorProxy alias only. It forwards `gpt-5.6-sol` to the configured upstream, so your `UPSTREAM_OPENAICOMPAT` endpoint and account must expose that model ID and support `/v1/responses`.

### Routing options

| Method | Example |
|---|---|
| Model alias through unified route | `model: "compatible-gpt-6.1-sol"` via `/v1/chat/completions`, with Responses wire mode |
| Provider-specific route | `POST /openaicompat/v1/chat/completions` with any model name |

### Chat Completions modes

Chat mode is the default. Cursor calls `/v1/chat/completions`, and cursorProxy forwards to upstream `/v1/chat/completions`.

| Mode | Env | What cursorProxy does | Best for |
|---|---|---|---|
| `passthrough` | `OPENAICOMPAT_WIRE_API=chat` | Keeps the Chat payload mostly unchanged. | Standard OpenAI-compatible Chat gateways. |
| `facade` | `OPENAICOMPAT_WIRE_API=chat` + `OPENAICOMPAT_CHAT_CACHE_MODE=facade` | Normalizes cache-hit usage counters when the upstream reports them. | Gateways with prompt-cache accounting but no remote state API. |
| `remote` | `OPENAICOMPAT_WIRE_API=chat` + `OPENAICOMPAT_CHAT_CACHE_MODE=remote` | Sends stable cache/session hints while the upstream owns state. | SubAPI-like gateways that own conversation/cache mapping. |

Example facade mode:

```bash
OPENAICOMPAT_WIRE_API=chat
OPENAICOMPAT_CHAT_CACHE_MODE=facade
UPSTREAM_OPENAICOMPAT=https://your-gateway.example/v1
OPENAICOMPAT_API_KEY=sk-...
```

Example remote mode:

```bash
OPENAICOMPAT_WIRE_API=chat
OPENAICOMPAT_CHAT_CACHE_MODE=remote
UPSTREAM_OPENAICOMPAT=https://your-subapi-gateway.example/v1
OPENAICOMPAT_API_KEY=sk-...
```

> [!NOTE]
> Chat cache modes do not create cache hits by themselves. The upstream gateway must implement prompt caching or remote state behavior.

### Responses API mode

Use Responses mode only when your upstream supports `/v1/responses`.

```bash
OPENAICOMPAT_WIRE_API=responses
UPSTREAM_OPENAICOMPAT=https://api.example.com
OPENAICOMPAT_API_KEY=sk-...
OPENAICOMPAT_CACHE_HIT_MODE=default
OPENAICOMPAT_REASONING_EFFORT=max
```

When enabled, Cursor still calls `/v1/chat/completions`, while cursorProxy forwards compatible requests to upstream `/v1/responses` and maps the response back to Chat Completions format.

For multimodal requests, cursorProxy also rewrites Chat Completions content parts into Responses content parts before forwarding. Text parts become `input_text`, image attachments sent as `image_url` become `input_image` with the same URL or data URI, and provider-specific content metadata is removed so strict Responses gateways do not reject the request.

| Setting | Purpose |
|---|---|
| `OPENAICOMPAT_WIRE_API=responses` | Enables Responses wire format. |
| `OPENAICOMPAT_CACHE_HIT_MODE=default` | Default Responses behavior: `store:true`, `previous_response_id` chaining, and a stateless retry for some tool-result turns. |
| `OPENAICOMPAT_CACHE_HIT_MODE=sub2api` | Optional Responses-mode behavior for sub2api-like gateways that need `compat_cc_*` prompt keys, session anchors, stale response cleanup, and unsupported-scope suppression. |
| `OPENAICOMPAT_CACHE_HIT_MODE=halo` | Halo-compatible prompt/session handling, stateless tool-output turns, and extra Cursor MCP tool-call compatibility handling. |
| `OPENAICOMPAT_CACHE_HIT_MODE=passion8` | Halo-compatible prompt/session handling and stateless tool-output turns while preserving upstream tool schemas unchanged. |
| `OPENAICOMPAT_REASONING_EFFORT` | Optional effort override. Allowed values: `none`, `minimal`, `low`, `medium`, `high`, `xhigh`, `max`. GPT-5.5 requests fall back from `max` to `xhigh`; GPT-5.6 Sol can receive `max`. |

> [!WARNING]
> A plain Chat Completions gateway will not work in Responses mode. Confirm that the upstream supports `/v1/responses`, `store: true`, and `previous_response_id` before enabling it.

Streaming Responses requests stay HTTP `200` after headers have been forwarded, even if the upstream later reports `response.failed`, `response.incomplete`, a stream error, timeout, cancellation, or truncated EOF. Use the always-on `OAI_STREAM_LIFECYCLE` log to determine the final outcome:

```text
OAI_STREAM_LIFECYCLE wire: responses status: 200 headersMs: <n> firstEventMs: <n> terminal: completed terminalMs: <n> totalMs: <n> doneSeen: true reads: <n> timedOut: false cancelled: false stage: (none)
```

Only `terminal: completed` is a successful stream and permits response-ID caching. Abnormal streams end with a normalized SSE error and `data: [DONE]` when the client connection remains writable, and their response IDs are not reused. `UPSTREAM_CONNECT_TIMEOUT_MS` applies only until headers arrive. `STREAM_TIMEOUT_SECONDS` is a total stream cap, not an idle timeout; Docker defaults it to `0` (disabled), while Vercel and EdgeOne have platform-safe defaults.

### GPT-6 coding setup

For the native OpenAI API, use:

```env
UPSTREAM_OPENAICOMPAT=https://api.openai.com
OPENAICOMPAT_DEFAULT_MODEL=gpt-6.1-sol
OPENAICOMPAT_WIRE_API=responses
OPENAICOMPAT_REASONING_EFFORT=high
CURSORPROXY_MODELS=compatible-gpt-6.1-sol,compatible-gpt-6-astra,compatible-gpt-6-luna
```

Configure your API key and KV backend separately. The proxy's global wire default remains Chat; changing a model does not switch the protocol. Astra and 6.1 Sol require Responses for tools. Luna supports Chat function calls with `reasoning_effort: none`; use Responses for reasoning with tools. Native requests using an unsupported Chat/tool combination return a configuration error before forwarding.

On `api.openai.com`, Astra and 6.1 Sol map `none` to `low`, and GPT-6 maps `minimal` to `low`. Sampling and log-probability requests are removed unless the effective effort is explicitly `none`. Legacy `prompt_cache_retention` is migrated to `prompt_cache_options: {"ttl":"30m"}`; explicit modern options take precedence. Custom gateways retain their own effort, sampling and retention behavior. Responses usage preserves `cache_write_tokens` when supplied upstream. Opt-in prompt-cache key modes recognize GPT-6 as well as GPT-5/Codex.

See the [GPT-6 migration guide](https://developers.openai.com/api/docs/guides/latest-model/gpt-6-astra#migration-quickstart) and [prompt caching guide](https://developers.openai.com/api/docs/guides/prompt-caching). Gateway access, cache billing and support for stateful follow-up requests still depend on the upstream.

### Existing GPT-5.6 Sol deployments

OpenAI's `gpt-5.6` model alias targets `gpt-5.6-sol`, its flagship GPT-5.6 model. Do not treat the following capabilities as interchangeable:

| Capability | OpenAI behavior | cursorProxy configuration |
|---|---|---|
| Reasoning effort | GPT-5.6 Sol supports `none`, `low`, `medium`, `high`, `xhigh`, and `max`. `max` is the highest single-model effort and favors quality over latency and cost. GPT-5.5 supports up to `xhigh`, so cursorProxy forwards `xhigh` when `OPENAICOMPAT_REASONING_EFFORT=max` is configured for GPT-5.5. | Set `OPENAICOMPAT_REASONING_EFFORT=max` for a compatible upstream that supports it. The generic proxy setting also permits `minimal` for other compatible models, but it is not a GPT-5.6 Sol effort. |
| Reasoning mode | The Responses API supports `standard` (default) and `pro`. `pro` performs more model work and is independent of reasoning effort. | cursorProxy has no dedicated environment setting for reasoning mode. Do not use `pro` as an effort value. |
| Multi-agent orchestration | OpenAI's `ultra` product setting coordinates multiple agents. Its API counterpart is the Responses multi-agent beta for ultra-like workflows, not a higher effort tier. | cursorProxy has no `ultra` or multi-agent configuration setting. Do not set `OPENAICOMPAT_REASONING_EFFORT=ultra`. |

`OPENAICOMPAT_REASONING_EFFORT=ultra` is invalid and is ignored in favor of the client-sent effort. A compatible upstream must independently support every model, endpoint, and Responses parameter used through this proxy.

For GPT-5.6 Sol in Responses mode, use `xhigh` when its lower cost and latency are preferable, and reserve `max` for the hardest quality-first workloads. See OpenAI's [GPT-5.6 launch](https://openai.com/index/gpt-5-6/), [latest-model guidance](https://developers.openai.com/api/docs/guides/latest-model), and [reasoning guide](https://developers.openai.com/api/docs/guides/reasoning).

Use `halo` or `passion8` only after confirming the upstream Responses API
benefits from `prompt_cache_key` plus a `Session_id` header. Both modes derive
the same `halo_*` keys, forward or derive `Session_id`, use the shared
`"halo"` response-chain KV scope and `OAI_RESP_HALO_*` diagnostics, send
tool-output turns stateless first, keep Cursor MCP discovery calls compatible,
and preserve ordinary tool-call argument forwarding.

Use `halo` when your deployment needs extra compatibility handling for Cursor
MCP discovery and tool calls. It resolves a conflicting discovery request that
contains an exact server/tool lookup plus a pattern by keeping the exact lookup,
and it relaxes nested MCP tool-argument schemas when needed. Use `passion8`
when the same Halo-compatible prompt/session behavior works better while
preserving populated discovery arguments and upstream tool schemas unchanged.

Some compatible gateways support `previous_response_id` for normal turns but may reject a tool-result follow-up with an error like `No tool call found for function call output`. In `default` Responses mode, cursorProxy retries the turn once without `previous_response_id` and sends the full input array so the upstream can match the tool call and output in the same request. The retry is logged as `OAI_TOOL_OUTPUT_RETRY`. In `halo` and `passion8`, tool-result turns skip `previous_response_id` on the first attempt and send the full input array immediately. `sub2api` keeps its separate behavior and does not use this fallback.

### Opt-in reasoning cache

For Chat Completions gateways that return DeepSeek-style `reasoning_content`, you can enable cursorProxy's reasoning bridge:

```bash
OPENAICOMPAT_REASONING_CACHE=true
```

Keep this disabled for gateways where the upstream owns state itself, especially when using `OPENAICOMPAT_CHAT_CACHE_MODE=remote`.

### OpenAI-compatible env vars

| Env var | Purpose |
|---|---|
| `OPENAICOMPAT_API_KEY` | Upstream API key sent as `Authorization: Bearer`. |
| `UPSTREAM_OPENAICOMPAT` | Upstream base URL. A trailing `/v1` is tolerated. |
| `OPENAICOMPAT_DEFAULT_MODEL` | Default model when the client omits one. |
| `OPENAICOMPAT_REASONING_CACHE` | Enables reasoning reuse in Chat mode. Default: off. |
| `OPENAICOMPAT_WIRE_API` | `chat` or `responses`. Default: `chat`. |
| `OPENAICOMPAT_CHAT_CACHE_MODE` | `passthrough`, `facade`, or `remote`. Chat mode only. |
| `OPENAICOMPAT_CACHE_HIT_MODE` | `default`, `sub2api`, `halo`, or `passion8`. Responses mode only. |
| `OPENAICOMPAT_REASONING_EFFORT` | Optional effort override for Chat and Responses modes. |

## Anthropic-compatible (`anthropiccompat`)

Use this for an upstream endpoint that speaks Anthropic Messages API.

### Basic setup

```bash
ANTHROPICCOMPAT_API_KEY=sk-ant-your-key
UPSTREAM_ANTHROPICCOMPAT=https://api.anthropic.com
ANTHROPICCOMPAT_DEFAULT_MODEL=claude-sonnet-5-5
```

### Usage in Cursor

1. Add `compatible-claude-sonnet-5-5`, `compatible-claude-opus-5-5`, `compatible-claude-haiku-5-5`, or `compatible-claude-fable-5-1` to `CURSORPROXY_MODELS`. Older aliases keep their targets.
2. In Cursor Settings > Models, select the desired compatible model.
3. cursorProxy forwards the corresponding Anthropic model upstream and maps responses back to OpenAI-compatible format.

### Auth modes

| `ANTHROPICCOMPAT_AUTH_MODE` | Header sent upstream |
|---|---|
| `api-key` (default) | `x-api-key: <key>` |
| `bearer` | `Authorization: Bearer <key>` |

Use `bearer` when your Anthropic-compatible endpoint expects bearer authentication instead of `x-api-key`.

### Opt-in Claude thinking cache

If your upstream returns Claude thinking/signature blocks and you want reuse across turns, enable:

```bash
ANTHROPICCOMPAT_THINKING_CACHE=true
```

### Anthropic-compatible env vars

| Env var | Purpose |
|---|---|
| `ANTHROPICCOMPAT_API_KEY` | Upstream API key. |
| `UPSTREAM_ANTHROPICCOMPAT` | Upstream base URL. |
| `ANTHROPICCOMPAT_AUTH_MODE` | `api-key` or `bearer`. |
| `ANTHROPICCOMPAT_DEFAULT_MODEL` | Default model when the client omits one. |
| `ANTHROPICCOMPAT_THINKING_CACHE` | Enables Claude thinking block reuse. Default: off. |

## Cache mode selection guidance

Before choosing cache settings for a new OpenAI-compatible upstream, verify the upstream behavior directly:

| Confirmed upstream behavior | Suggested cursorProxy setting |
|---|---|
| Standard Chat Completions only | `OPENAICOMPAT_WIRE_API=chat` |
| Chat Completions reports cache-hit usage only | `OPENAICOMPAT_WIRE_API=chat` + `OPENAICOMPAT_CHAT_CACHE_MODE=facade` |
| Chat Completions owns session/cache state using prompt/session hints | `OPENAICOMPAT_WIRE_API=chat` + `OPENAICOMPAT_CHAT_CACHE_MODE=remote` |
| `/v1/responses` supports server-side state replay | `OPENAICOMPAT_WIRE_API=responses` |
| `/v1/responses` needs Halo-compatible prompt/session handling, stateless tool-output turns, and Cursor MCP tool-call compatibility handling | `OPENAICOMPAT_WIRE_API=responses` + `OPENAICOMPAT_CACHE_HIT_MODE=halo` |
| `/v1/responses` needs Halo-compatible prompt/session handling and stateless tool-output turns, but should keep upstream tool schemas unchanged | `OPENAICOMPAT_WIRE_API=responses` + `OPENAICOMPAT_CACHE_HIT_MODE=passion8` |

Do not enable a mode because another provider needs it. Probe the upstream and
pick the simplest mode that matches the vendor you actually operate.
