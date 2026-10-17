# Architecture

This page explains the runtime behavior that operators need to understand when deploying and troubleshooting cursorProxy.

## Request flow

A client sends OpenAI-compatible requests to a single base URL, usually `https://<your-host>/v1`. Each chat request contains a `model` value, and cursorProxy uses that model to choose the upstream provider.

```mermaid
flowchart TB
    Client["Cursor or OpenAI-compatible client"]
    Proxy["cursorProxy deployment"]
    Auth["Validate proxy API key"]
    Route["Route by model name"]
    Cache["KV-backed context reuse"]
    Vision["Vision bridge when needed"]
    Provider["Upstream provider API"]
    Response["OpenAI-compatible response"]

    Client -->|"POST /v1/chat/completions"| Proxy
    Proxy --> Auth
    Auth --> Route
    Route --> Cache
    Cache --> Vision
    Vision --> Provider
    Provider --> Response
    Response --> Client
```

At a high level, cursorProxy:

1. Checks `CURSORPROXY_API_KEY` when configured.
2. Resolves the upstream provider from the model name.
3. Restores cached reasoning or upstream response state when available.
4. Converts images to text only for models that cannot accept images directly.
5. Sends the request with server-side provider credentials.
6. Maps the upstream response back to OpenAI Chat Completions shape.

## Provider routing

| Model pattern | Provider |
|---|---|
| TokenRouter family prefixes or `tokenrouter/` prefix | TokenRouter |
| `deepseek*` | DeepSeek |
| `kimi*` | Kimi / Moonshot, or Azure Foundry Kimi when `UPSTREAM_KIMI` points to Azure |
| `MiniMax*` / `minimax*` | MiniMax |
| `mimo*` | Xiaomi MiMo |
| `glm*` / `GLM*` | GLM / ZHIPU AI / Z.AI |
| `fireworks/*` or Fireworks fully qualified IDs | Fireworks AI |
| `gpt-*` / `o*` | Azure OpenAI |
| `gpt-general` | Azure OpenAI alias target |
| `claude*` | Azure Anthropic |
| `compatible-*` / `cursor-openai-*` aliases | OpenAI- or Anthropic-compatible providers |

The `cursorproxy/` prefix returned by model discovery is a client-facing prefix. The proxy strips it before sending requests upstream.

## KV-backed features

KV storage is optional for basic routing but strongly recommended. It powers:

| Feature | Benefit when KV is configured |
|---|---|
| Reasoning reuse | Multi-turn reasoning models continue correctly instead of losing hidden reasoning context. |
| Azure OpenAI response chaining | Follow-up turns can reuse upstream state instead of resending the full context. |
| OpenAI-compatible Responses chaining | Compatible `/v1/responses` gateways can use `previous_response_id` when supported. |
| Claude thinking reuse | Claude adaptive-thinking blocks can be reused on follow-up turns. |
| Image-description cache | Repeated screenshots do not need to be described again. |

If KV is missing, cursorProxy falls back to stateless behavior where possible. Some providers may produce lower-quality follow-ups or require more tokens. TokenRouter K3 and TokenRouter DeepSeek tool loops in particular need KV so prior reasoning can be restored.

## Vision behavior

```mermaid
flowchart LR
    Message["Message with image"]
    Native{"Target model supports vision?"}
    Direct["Forward image upstream"]
    Bridge["Describe image with vision backend"]
    Text["Forward text description"]

    Message --> Native
    Native -->|"Yes"| Direct
    Native -->|"No"| Bridge
    Bridge --> Text
```

Native-vision models such as DeepSeek Flash, Kimi, TokenRouter K3, TokenRouter Qwen3.8-Max, MiniMax M3, MiMo multimodal variants, Azure models, and visual GLM models receive images directly. Text-only models such as DeepSeek V4 Pro, TokenRouter DeepSeek V4, TokenRouter GLM 5.2/5.3 (`z-ai/glm-5.2*`, `z-ai/glm-5.3*`), MiniMax M2.x, MiMo text-only variants, and native GLM-5.3 (ZHIPU AI / Z.AI Coding Plan) use the vision bridge.

## Azure bridges

Azure Foundry uses two upstream APIs:

| Provider | Upstream API | User-visible behavior |
|---|---|---|
| Azure OpenAI | Responses API | Requests from Cursor are converted to Responses format and responses are mapped back to Chat Completions. KV can store response IDs for server-side state reuse. |
| Azure Anthropic | Anthropic Messages API | Requests and streams are converted between OpenAI-compatible and Anthropic formats. Claude adaptive-thinking reuse is available with KV. |

See [Azure](Azure) for configuration details.

## TLS and secrets

```mermaid
flowchart TB
    Client["Client"]
    Deployment["cursorProxy deployment"]
    Provider["Provider API"]

    Client -->|"HTTPS with proxy API key"| Deployment
    Deployment -->|"HTTPS with provider API key"| Provider
```

- The client only receives and sends `CURSORPROXY_API_KEY`.
- Upstream provider keys stay in deployment environment variables.
- HTTPS is used on both sides of the proxy.
- The proxy must read and modify JSON inside the deployment runtime so it can route providers, restore reasoning, bridge vision, and map response formats.

## Deployment modes

| Mode | Typical KV backend | Notes |
|---|---|---|
| Vercel Edge | Upstash Redis REST | Simple hosted deployment with edge runtime. |
| Docker / Docker Compose | Local Redis or Upstash | Best for self-hosting and local control. |
| EdgeOne Pages | EdgeOne KV binding | Uses Cloud Functions with built-in KV support. |

See [Deployment](Deployment) for setup instructions.
