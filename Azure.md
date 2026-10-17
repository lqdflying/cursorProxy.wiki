# Azure Foundry Configuration

cursorProxy supports Azure Foundry through two upstream APIs:

| cursorProxy provider | Azure API | Model routing |
|---|---|---|
| Azure OpenAI | Responses API | `gpt-*`, `o*`, and `gpt-general` |
| Azure Anthropic | Anthropic Messages API | `claude*` |

You can also route Kimi deployments hosted on Azure Foundry through the regular `kimi` provider by setting `UPSTREAM_KIMI`.

## Required environment variables

```env
AZURE_FOUNDRY_API_KEY=xxxxxxxx
AZURE_FOUNDRY_RESOURCE=your-foundry-resource
```

Default URLs when no endpoint override is set:

| Provider | Default URL |
|---|---|
| Azure OpenAI | `https://{resource}.cognitiveservices.azure.com/openai/responses?api-version={version}` |
| Azure Anthropic | `https://{resource}.services.ai.azure.com/anthropic/v1/messages` |

Use `AZURE_OPENAI_ENDPOINT` or `AZURE_ANTHROPIC_ENDPOINT` only when your Azure setup requires a custom endpoint.

## Azure OpenAI (`gpt-*`, `o*`)

Cursor sends OpenAI Chat Completions requests. cursorProxy forwards them to Azure OpenAI Responses API and maps responses back to OpenAI-compatible shape for Cursor.

### Server-side conversation state

With KV configured, cursorProxy can save Azure response IDs and reuse them on follow-up turns:

```text
Turn 1: full input sent → Azure returns resp_abc → cached in KV
Turn 2: new messages + previous_response_id=resp_abc → Azure reuses prior state
```

This can reduce repeated context and reasoning cost. On KV miss or missing KV backend, cursorProxy falls back to stateless mode and forwards the full context.

### Reasoning effort

`AZURE_OPENAI_REASONING_EFFORT` can force reasoning effort for Azure OpenAI reasoning models.

| Value | Description |
|---|---|
| `none` | No reasoning, when supported by the model |
| `minimal` | Minimal reasoning |
| `low` | Low reasoning depth |
| `medium` | Medium reasoning depth |
| `high` | High reasoning depth |
| `xhigh` | Extended reasoning, model support varies |
| `max` | Supported for GPT-6 and GPT-5.6 Responses deployments |

If unset, cursorProxy preserves the client-requested effort where applicable.

GPT-6.1 Sol, GPT-6 Astra and GPT-6 Luna use this Responses route. Set the model to your actual deployment name; `gpt-general` can point to that deployment. The proxy recognizes published GPT-6 names for reasoning handling. Arbitrary deployment names cannot identify the underlying model, so use a matching model name when creating deployments that need automatic parameter handling. For recognized GPT-6 models, sampling is preserved at explicit effort `none` and removed otherwise; public OpenAI's `none` → `low` conversion is not imposed on Azure. See [Azure reasoning models](https://learn.microsoft.com/azure/foundry/openai/how-to/reasoning). Regional access and deployment availability must be checked in your Azure account.

## `cursorproxy/gpt-general` alias

`gpt-general` is a stable public alias that can point to a real Azure OpenAI deployment. This lets you retarget the backend without changing every client configuration.

```env
AZURE_OPENAI_GENERAL_ALIAS_TARGET=gpt-6.1-sol
AZURE_OPENAI_GENERAL_REASONING_EFFORT=medium
CURSORPROXY_MODELS=MiniMax-M3,gpt-general
```

| Setting | Purpose |
|---|---|
| `AZURE_OPENAI_GENERAL_ALIAS_TARGET` | Real Azure OpenAI deployment behind `gpt-general`. Required for the alias. |
| `AZURE_OPENAI_GENERAL_REASONING_EFFORT` | Optional reasoning-effort override only for alias requests. |

> [!NOTE]
> Cursor chooses some tools and image-validation paths from the model name it sees. `gpt-general` works well for image-bearing Azure OpenAI requests, but it does not receive Cursor's `apply_patch` tool. See [Known Issues](Known-Issues) for the current trade-off.

## Azure Anthropic (`claude*`)

Cursor sends OpenAI-compatible requests, and cursorProxy forwards them to Azure Anthropic Messages API.

### Claude adaptive thinking cache

When Claude adaptive thinking is enabled and KV is configured, cursorProxy can store thinking blocks from a response and reuse them on later turns. This reduces repeated thinking cost while keeping the client-facing response in OpenAI-compatible format.

### Effort control

| Variable | Values | Description |
|---|---|---|
| `AZURE_ANTHROPIC_THINKING` | Model-dependent: `adaptive`, `disabled`, `between_tools` | Default when omitted; see the model restrictions below. |
| `AZURE_ANTHROPIC_EFFORT` | `low`, `medium`, `high`, `xhigh`, `max` | Default when omitted; `xhigh` requires a new Claude model below. |

The fallback model is `claude-sonnet-5-5`. Explicit older models remain available. The new models all default to adaptive thinking upstream, including when the request omits `thinking`; KV reuse also works in that case. Temperature, top-p and top-k are removed for these models, and manual thinking budgets return HTTP 400.

| Model | Default effort | Thinking and tool restrictions |
|---|---|---|
| `claude-sonnet-5-5` | high | Always thinking; `between_tools` is supported at low/medium/high. Forced tool choices are unsupported. |
| `claude-opus-5-5` | medium | Always adaptive; forced tool choices are unsupported. |
| `claude-fable-5-1` | high | Always adaptive; forced tool choices are unsupported. |
| `claude-haiku-5-5` | medium | Can disable thinking at low/medium/high; xhigh/max require adaptive thinking. Forced tool choices remain supported. |

All four accept low/medium/high/xhigh/max effort. Invalid combinations return a clear HTTP 400, including a previously configured `AZURE_ANTHROPIC_THINKING=disabled` on Sonnet 5.5. Update that setting before switching. Thinking from these models is reused only with the same model, endpoint/account, system prompt and tools. Changing those settings starts a fresh thinking cache. Empty thinking blocks carrying a signature are preserved.

The same model restrictions apply through the new `compatible-claude-*` aliases, with `ANTHROPICCOMPAT_THINKING_CACHE=true` required for cache reuse. Check availability in your Foundry deployment. Official migration guides: [Sonnet](https://platform.claude.com/docs/en/models/sonnet-5-5/migration-guide), [Opus](https://platform.claude.com/docs/en/models/opus-5-5/migration-guide), [Haiku](https://platform.claude.com/docs/en/models/haiku-5-5/migration-guide), [Fable](https://platform.claude.com/docs/en/models/fable-5-1/migration-guide).

## Azure Foundry Kimi

Route Kimi models through Azure Foundry by using the `kimi` provider with Azure credentials:

```env
UPSTREAM_KIMI=https://<resource>.services.ai.azure.com/openai
KIMI_API_KEY=<your-azure-foundry-key>
CURSORPROXY_MODELS=Kimi-K2.6
```

> [!IMPORTANT]
> Do not include a trailing `/v1/` in `UPSTREAM_KIMI`. cursorProxy appends `/v1/chat/completions` itself. Setting the full `/openai/v1/` base can produce `404 Resource not found` because the path is duplicated.

## Content filter diagnostics

Azure OpenAI can return HTTP 200 but no useful content if the Azure AI Foundry content filter stops the response. This is an Azure content-filter decision, not a cursorProxy routing or authentication issue.

Common operator actions:

- Review the content filter attached to your Azure deployment.
- Use the least-blocking harm-category settings your tenant allows.
- Set Prompt Shields to annotate-only if permitted by your Azure policy.

> [!NOTE]
> Content-filter-blocked responses are not reused through server-side conversation state.
