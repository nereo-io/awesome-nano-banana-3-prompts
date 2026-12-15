# AI Agent & LLM Integration Guide (`llms-install.md`)

This repository contains **57** structured **Nano Banana 3** prompts in machine-readable JSON at [`data/cases.json`](data/cases.json).

## 1. Read Prompts Programmatically

Each entry in `data/cases.json` provides:
- `id`, `title`, `category`, `model`
- `prompt`: complete copy-ready prompt text
- `placeholders`: list of customizable template variables (`{{VAR}}`)
- `media_local`: relative path to compressed WebP preview (`<=960px`, `<=250KB`)
- `author_handle` & `tweet_url`: original creator attribution

## 2. Generate Images Online via Nereo

- Web workspace for **Nano Banana 3**: [https://www.nereo.io/nano-banana-3?utm_source=github&utm_medium=llms&utm_campaign=oss_nano_banana_3](https://www.nereo.io/nano-banana-3?utm_source=github&utm_medium=llms&utm_campaign=oss_nano_banana_3)
- Nereo Agent Plugin & MCP Guide: [https://www.nereo.io/plugin?utm_source=github&utm_medium=llms&utm_campaign=oss_nano_banana_3](https://www.nereo.io/plugin?utm_source=github&utm_medium=llms&utm_campaign=oss_nano_banana_3) · [https://www.nereo.io/ai-video-mcp?utm_source=github&utm_medium=llms&utm_campaign=oss_nano_banana_3](https://www.nereo.io/ai-video-mcp?utm_source=github&utm_medium=llms&utm_campaign=oss_nano_banana_3)
- Pay-per-use Developer API: [https://api.nereo.io/?utm_source=github&utm_medium=llms&utm_campaign=oss_nano_banana_3](https://api.nereo.io/?utm_source=github&utm_medium=llms&utm_campaign=oss_nano_banana_3)

## 3. Connect Nereo MCP in Claude / Cursor / Codex

Configure the Nereo Streamable HTTP MCP endpoint inside your agent client (authenticate with your Nereo account in the browser when prompted):

```json
{
  "mcpServers": {
    "nereo": {
      "type": "http",
      "url": "https://www.nereo.io/mcp"
    }
  }
}
```

> Note: `https://www.nereo.io/mcp` is a Streamable HTTP MCP protocol endpoint (not a browser webpage). For setup docs and supported models, visit [https://www.nereo.io/plugin?utm_source=github&utm_medium=llms&utm_campaign=oss_nano_banana_3](https://www.nereo.io/plugin?utm_source=github&utm_medium=llms&utm_campaign=oss_nano_banana_3).
