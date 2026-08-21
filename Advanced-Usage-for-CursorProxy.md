# Advanced Usage for CursorProxy

While cursorProxy is designed primarily for **Cursor IDE**, its OpenAI-compatible API makes it usable with any OpenAI-compatible client — including the **OAI VSCode Plugin** and other editors like VS Code, Windsurf, or Zed.

---

## OAI VSCode Plugin

The [OAI VSCode Plugin](https://marketplace.visualstudio.com/items?itemName=oaicopilot.oaicopilot) (OAI Copilot) is an alternative AI assistant for VS Code that connects to any OpenAI-compatible API endpoint. You can point it at your cursorProxy instance to use DeepSeek, Kimi, MiniMax, MiMo, GLM, TokenRouter, and Azure-backed models directly inside VS Code.

### Configuration

Add the following to your VS Code `settings.json`:

```json
{
  "oaicopilot.baseUrl": "https://<your-host>/v1",
  "oaicopilot.models": [
    {
      "id": "deepseek-v4-flash",
      "owned_by": "deepseek",
      "vision": true,
      "context_length": 1048576,
      "max_tokens": 65536,
      "reasoning_effort": "high"
    },
    {
      "id": "kimi-k3",
      "owned_by": "moonshot",
      "vision": true,
      "context_length": 1048576,
      "max_tokens": 1048576,
      "reasoning_effort": "max"
    },
    {
      "id": "minimax-m2.7",
      "owned_by": "minimax",
      "vision": true,
      "context_length": 196608,
      "max_tokens": 65536
    },
    {
      "id": "GLM-5.2",
      "owned_by": "zhipu",
      "vision": true,
      "context_length": 131072,
      "max_tokens": 65536
    },
    {
      "id": "moonshotai/kimi-k3",
      "owned_by": "tokenrouter",
      "vision": true,
      "context_length": 1048576,
      "max_tokens": 1048576,
      "reasoning_effort": "max"
    },
    {
      "id": "deepseek/deepseek-v4-flash-0731",
      "owned_by": "tokenrouter",
      "vision": true,
      "context_length": 1048576,
      "max_tokens": 65536
    }
  ]
}
```

> [!IMPORTANT]
> Replace `https://<your-host>/v1` with your actual cursorProxy deployment URL, and ensure `CURSORPROXY_API_KEY` is set in the proxy's environment. You must also configure the OAI plugin's API key to match your `CURSORPROXY_API_KEY` value.

### Model Details

| Model | Provider | Context Length | Vision | Reasoning |
|---|---|---|---|---|
| `deepseek-v4-flash` | DeepSeek | 1,048,576 tokens | ✅ (via proxy vision bridge) | High-effort reasoning (proxy default) |
| `kimi-k3` | Moonshot/Kimi | 1,048,576 tokens | ✅ (native base64 / `ms://` image and video) | Always-on preserved thinking at `max` effort |
| `kimi-k2.7-code` | Moonshot/Kimi | 256,000 tokens | ✅ (native) | Always-on thinking (proxy omits `thinking` param) |
| `kimi-k2.6` | Moonshot/Kimi | 256,000 tokens | ✅ (native) | Thinking on by default |
| `minimax-m2.7` | MiniMax | 196,608 tokens | ✅ (via proxy vision bridge) | — |
| `mimo-v2.5-pro` | Xiaomi MiMo | (see upstream docs) | ✅ (via proxy vision bridge) | Thinking enabled by proxy |
| `mimo-v2.5` | Xiaomi MiMo | (see upstream docs) | ✅ (native multimodal) | Thinking enabled by proxy |
| `GLM-5.2` | GLM / ZHIPU AI | (see upstream docs) | ✅ (via proxy vision bridge) | Preserved thinking enabled by proxy |
| `moonshotai/kimi-k3` | TokenRouter | 1,048,576 tokens | ✅ (native base64) | Always-on preserved thinking at `max` effort |
| `deepseek/deepseek-v4-pro-0813` | TokenRouter | (see upstream docs) | ✅ (via proxy vision bridge) | Hit-only reasoning restore; tool loops replay prior reasoning |
| `deepseek/deepseek-v4-flash-0731` | TokenRouter | (see upstream docs) | ✅ (via proxy vision bridge) | Hit-only reasoning restore; tool loops replay prior reasoning |
| `qwen/qwen3.8-max` | TokenRouter | (see upstream docs) | ✅ (native images) | Cursor `thinking` stripped; `reasoning_effort` clamped to `xhigh`, `medium`, or `low` (`max`/`high` → `xhigh`) |
| `z-ai/glm-5.2` | TokenRouter | 1,000,000 tokens | ✅ (via proxy vision bridge) | Cursor `thinking` stripped; valid `reasoning_effort` forwarded; no GLM-native `thinking`/`tool_stream` injection |
| `z-ai/glm-5.3` | TokenRouter | (see upstream docs) | ✅ (via proxy vision bridge) | Same GLM policy as 5.2; tried even if TokenRouter has not listed the model |

### How It Works

1. **OAI Plugin** sends requests to `https://<your-host>/v1` with the model ID and your API key.
2. **cursorProxy** routes the request to the correct upstream provider based on the model name.
3. **Reasoning reuse** and **vision bridging** work the same way they do for Cursor.
4. The client receives a normal OpenAI-compatible response.

See [Provider Behavior](Provider-Behavior) for provider-specific routing and vision details. Use TokenRouter catalog IDs such as `moonshotai/kimi-k3` rather than native `kimi-k3` if the request should go to PaleBlueDot TokenRouter.

### Setting the API Key

In VS Code with the OAI Plugin installed, configure the API key:

```json
{
  "oaicopilot.apiKey": "<your-cursorproxy-api-key>"
}
```

Or via the VS Code command palette: **OAI Copilot: Set API Key**.

---

## Other OpenAI-Compatible Clients

The same pattern works for any tool that speaks the OpenAI chat completions API:

| Client | Base URL | Notes |
|---|---|---|
| **VS Code (OAI Plugin)** | `https://<host>/v1` | Configure `oaicopilot.baseUrl` and `oaicopilot.models` |
| **Windsurf** | `https://<host>/v1` | Set as custom provider in settings |
| **Zed** | `https://<host>/v1` | Add as an OpenAI-compatible provider |
| **Cline / Roo Code** | `https://<host>/v1` | Works out of the box with OpenAI-compatible providers |
| **Open WebUI** | `https://<host>/v1` | Add as an OpenAI API connection |
| **Continue.dev** | `https://<host>/v1` | Configure as OpenAI provider |

> [!NOTE]
> When using cursorProxy with non-Cursor clients, the proxy still handles reasoning caching and vision bridging automatically. The client does not need to know or care about `reasoning_content` — the proxy manages it transparently.

---

## See Also

- [Configuration](Configuration) — Environment variables and client setup
- [Architecture](Architecture) — User-facing request flow and deployment modes
- [Deployment](Deployment) — Deploying cursorProxy to Vercel, Docker, or EdgeOne
