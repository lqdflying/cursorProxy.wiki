# cursorProxy — Multi-Provider Reasoning & Vision Proxy

cursorProxy is a lightweight OpenAI-compatible proxy for **DeepSeek**, **Kimi**, **MiniMax**, **Xiaomi MiMo**, **GLM / ZHIPU AI**, **Fireworks AI**, **TokenRouter**, **Azure Foundry**, and generic OpenAI/Anthropic-compatible endpoints.

It is designed for Cursor and other OpenAI-compatible clients. You point the client at your own deployment, keep provider keys on the server, and let cursorProxy route each model to the right upstream.

## What cursorProxy does

- **One OpenAI-compatible entry point:** use `https://<your-host>/v1` from Cursor or another compatible client.
- **Provider routing:** model names such as `deepseek-*`, `kimi-*`, `MiniMax-*`, `mimo-*`, `glm-*`, `gpt-*`, `claude-*`, TokenRouter catalog IDs such as `moonshotai/kimi-k3`, and compatible aliases route to the correct upstream provider.
- **Reasoning continuity:** for providers that require prior reasoning to be returned on follow-up turns, cursorProxy stores and restores that reasoning so multi-turn chats and tool loops keep working.
- **Server-side conversation state:** Azure OpenAI and compatible Responses-mode deployments can reuse upstream conversation state through `previous_response_id` when KV storage is configured.
- **Vision bridge:** for text-only models, pasted images are described by a vision backend and forwarded as text. Models with native vision receive images directly.
- **Format adapters:** Azure OpenAI Responses and Azure Anthropic Messages are mapped back to OpenAI Chat Completions format for clients.

> [!IMPORTANT]
> Configure a KV backend for best multi-turn quality and lower repeated reasoning cost. Without KV, the proxy still routes requests, but reasoning reuse, response-ID chaining, Claude thinking reuse, and image-description caching are degraded or disabled.

## Quick links

- [Deployment](Deployment) — deploy on Vercel, Docker, EdgeOne Pages, or behind Nginx
- [Configuration](Configuration) — API keys, Cursor setup, model routing, and discovery
- [Environment Variables](Environment-Variables) — full user-facing environment variable reference
- [Provider Behavior](Provider-Behavior) — provider-specific behavior and model caveats
- [Azure](Azure) — Azure OpenAI, Azure Anthropic, aliases, and Azure Foundry Kimi
- [Compatible Providers](Compatible-Providers) — generic OpenAI- and Anthropic-compatible endpoints
- [Known Issues](Known-Issues) — current Cursor-side limitations and workarounds
- [Advanced Usage](Advanced-Usage-for-CursorProxy) — OAI VSCode Plugin and other compatible clients

## Basic setup flow

1. Deploy cursorProxy on Vercel, Docker, or EdgeOne Pages.
2. Set `CURSORPROXY_API_KEY` to a random secret.
3. Add the provider API keys for the models you want to use.
4. Configure KV storage if you want full multi-turn quality and cache reuse.
5. In Cursor, add a custom model provider:

| Field | Value |
|---|---|
| Base URL | `https://<your-host>/v1` |
| API Key | Your `CURSORPROXY_API_KEY` |
| Model | A model from `GET /v1/models` or a manually entered model ID |

## Reasoning and vision in plain terms

Some reasoning models return hidden reasoning fields that clients do not send back on the next turn. cursorProxy stores those fields in KV and restores them when needed. This is transparent to the client: users see normal assistant messages, while the upstream provider receives the context it requires.

For image attachments, cursorProxy chooses one of two paths:

| Target model capability | What happens |
|---|---|
| Native vision | Image parts are forwarded to the upstream model. |
| Text-only | Images are converted to text descriptions through the configured vision backend. |

The default vision backend is MiniMax VL-01 and can reuse `MINIMAX_API_KEY`. OpenAI-compatible vision backends can also be configured with `VISION_API_PROVIDER=openai`.

## License

MIT
