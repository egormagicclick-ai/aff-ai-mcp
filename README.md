# AFF AI MCP Server

Remote MCP server that lets Claude, ChatGPT, Cursor, VS Code and Codex generate images, videos and voice with 150+ models: Veo 3.1, Kling 4.0, Seedance 2.5, Wan 3.0, Sora, Flux 3, GPT Image, Nano Banana Pro, Recraft, ElevenLabs and more.

The assistant lists tools and prices, quotes the cost, and runs only after you confirm. There is a daily spend cap ($20 by default), so an agent loop can't drain your balance.

- **Endpoint:** `https://aff-ai.com/mcp`
- **Transport:** Streamable HTTP
- **Auth:** OAuth 2.1 with dynamic client registration and PKCE. You paste the URL and approve: no API keys to copy.
- **Website:** https://aff-ai.com
- **Setup guide:** https://aff-ai.com/connect?lang=en

## Connect

### Claude (claude.ai and Claude Desktop)

Settings → Connectors → Add custom connector → paste `https://aff-ai.com/mcp` → sign in and approve.

### Claude Code

```bash
claude mcp add --transport http aff-ai https://aff-ai.com/mcp
```

### ChatGPT

Settings → Connectors → Create (developer mode) → paste `https://aff-ai.com/mcp` → sign in and approve.

### Cursor

Add to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "aff-ai": {
      "url": "https://aff-ai.com/mcp"
    }
  }
}
```

### VS Code

Add to `.vscode/mcp.json`:

```json
{
  "servers": {
    "aff-ai": {
      "type": "http",
      "url": "https://aff-ai.com/mcp"
    }
  }
}
```

### Other clients

Any MCP client that supports remote Streamable HTTP servers with OAuth can connect to `https://aff-ai.com/mcp`.

## Tools

Instead of one tool per model, the surface is generic, so new models appear without changing your client config.

| Tool | What it does |
|---|---|
| `list_tools` | List available models and tools with prices |
| `get_tool` | Get a tool's parameters |
| `quote_tool` | Get the exact price of a run before starting it |
| `run_tool` | Start a generation |
| `job_status` | Check an async job (video jobs are async) |
| `ask_agent`, `confirm_agent` | Ask the built-in agent to pick a model and settings, then confirm |
| `upload_file`, `list_files` | Upload source images, video or audio |
| `improve_prompt` | Rewrite a prompt for the chosen model |
| `describe_video`, `draft_scenes` | Analyze a video, draft scenes for a clip |
| `list_presets`, `get_preset`, `run_preset`, `run_status` | Ready-made recipes (model + settings + prompt) |
| `list_characters`, `list_voices` | Your trained characters and voices |
| `list_creatives` | Your past results |
| `get_balance` | Current balance |

## What you can do

- Text to image, photo editing by text, logos, banners, product shots up to 4K
- Text to video, image to video, multi-photo clips, first/last frame control
- Swap a person in a video from one photo while keeping motion, camera and background
- Voiceover, voice cloning, video dubbing into other languages, talking avatars from a photo
- Train your own character on a few photos

## Pricing

No subscription: you top up one balance and pay per result. Images from $0.01, video from $0.04 per second. The price is shown before every run, and if a model fails or refuses, the charge is refunded automatically.

Free ways to try it: the agent on the website has 15 free messages a day, and the Telegram bot [@affaicom_bot](https://t.me/affaicom_bot) gives 3 free generations.

## REST API

There is also a plain REST API with webhooks and per-key spend limits: https://aff-ai.com/api

## Support

support@aff-ai.com
