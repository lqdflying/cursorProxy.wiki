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
| `xhigh` | Maximum reasoning, model support varies |

If unset, cursorProxy preserves the client-requested effort where applicable.

## `cursorproxy/gpt-general` alias

`gpt-general` is a stable public alias that can point to a real Azure OpenAI deployment. This lets you retarget the backend without changing every client configuration.

```env
AZURE_OPENAI_GENERAL_ALIAS_TARGET=gpt-5.5-mini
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
| `AZURE_ANTHROPIC_THINKING` | `adaptive`, `disabled` | Default thinking mode when the request omits it. |
| `AZURE_ANTHROPIC_EFFORT` | `low`, `medium`, `high`, `max` | Default Claude effort when the request omits it. |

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
