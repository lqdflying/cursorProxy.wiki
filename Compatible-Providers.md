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

This re-injects `reasoning_content` into prior assistant turns on follow-up requests, same as the DeepSeek/Kimi providers.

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
| `compatible-claude-sonnet-4-6` | `anthropiccompat` | `claude-sonnet-4-6` |
| `compatible-claude-opus-4-6` | `anthropiccompat` | `claude-opus-4-6` |

To add custom aliases, edit `COMPATIBLE_MODEL_ALIASES` in `lib/models.js`.

---

## Environment variables reference

| Env Var | Provider | Purpose |
|---|---|---|
| `OPENAICOMPAT_API_KEY` | `openaicompat` | API key (sent as `Authorization: Bearer`) |
| `UPSTREAM_OPENAICOMPAT` | `openaicompat` | Base URL (default: `https://api.openai.com`) |
| `OPENAICOMPAT_DEFAULT_MODEL` | `openaicompat` | Default model when client omits it |
| `OPENAICOMPAT_REASONING_CACHE` | `openaicompat` | `true` to enable reasoning bridge (default: off) |
| `ANTHROPICCOMPAT_API_KEY` | `anthropiccompat` | API key |
| `UPSTREAM_ANTHROPICCOMPAT` | `anthropiccompat` | Base URL (default: `https://api.anthropic.com`) |
| `ANTHROPICCOMPAT_AUTH_MODE` | `anthropiccompat` | `api-key` (default) or `bearer` |
| `ANTHROPICCOMPAT_DEFAULT_MODEL` | `anthropiccompat` | Default model when client omits it |
| `ANTHROPICCOMPAT_THINKING_CACHE` | `anthropiccompat` | `true` to enable Claude thinking cache (default: off) |
