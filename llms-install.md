# AI Agent & LLM Installation Guide (`llms-install.md`)

This repository ships **4 installable Agent Skills** (`skills/`) and **64 structured Nano Banana 3 prompts** in machine-readable JSON (`data/cases.json`).

---

## Step 1: Pick & Install Agent Skills

| Skill | Use it when the user asks for |
| --- | --- |
| `nereo-nb3-ecom-kit` | Product detail pages, e-commerce hero shots, transparent cutouts, lifestyle swaps, or 3:4 / 1:1 / 9:16 ad sets from one product |
| `nereo-nb3-poster-studio` | Print-sharp 8K posters, magazine covers, retro travel posters, packaging key visuals, or typography-heavy layouts |
| `nereo-nb3-character-sheet` | Multi-angle character turnarounds, 3×3 expression sheets, RGBA game sprites, or Live2D-ready character parts |
| `nereo-nb3-parallax-assets` | Separated foreground/midground/background layers and interactive 2.5D parallax or relighting web showcases |

Install all four skills in one command (works with Claude Code, Codex, Cursor, OpenCode, and other compatible agents):

```bash
npx skills add nereo-io/awesome-nano-banana-3-prompts --skill '*' -g -y
```

Or install a single skill:

```bash
npx skills add nereo-io/awesome-nano-banana-3-prompts --skill nereo-nb3-ecom-kit
```

Manual fallback (sparse checkout):

```bash
git clone --depth 1 --filter=blob:none --sparse https://github.com/nereo-io/awesome-nano-banana-3-prompts.git /tmp/nereo-nb3-skills
git -C /tmp/nereo-nb3-skills sparse-checkout set skills
cp -R /tmp/nereo-nb3-skills/skills/* ~/.agents/skills/
```

---

## Step 2: Connect Nereo MCP Once (OAuth — No API Key Required)

All four skills run through Nereo's Streamable HTTP MCP server (`https://www.nereo.io/mcp`). Connecting is free; every paid generation quotes credits first and waits for your explicit approval.

- **Claude Code:**
  ```bash
  claude mcp add --transport http nereo https://www.nereo.io/mcp
  ```
- **Codex (Plugin + MCP + Live Skills):**
  ```bash
  codex plugin marketplace add nereo-io/marketplace --ref main
  codex plugin add nereo@nereo
  ```
- **Cursor / Claude / ChatGPT / Custom MCP Client:**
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

Setup guides & live model catalog:
- Web workspace for **Nano Banana 3**: [https://www.nereo.io/nano-banana-3?utm_source=github&utm_medium=llms&utm_campaign=oss_nano_banana_3](https://www.nereo.io/nano-banana-3?utm_source=github&utm_medium=llms&utm_campaign=oss_nano_banana_3)
- Nereo Agent Plugin & MCP Guide: [https://www.nereo.io/plugin?utm_source=github&utm_medium=llms&utm_campaign=oss_nano_banana_3](https://www.nereo.io/plugin?utm_source=github&utm_medium=llms&utm_campaign=oss_nano_banana_3) · [https://www.nereo.io/ai-video-mcp?utm_source=github&utm_medium=llms&utm_campaign=oss_nano_banana_3](https://www.nereo.io/ai-video-mcp?utm_source=github&utm_medium=llms&utm_campaign=oss_nano_banana_3)
- Pay-per-use Developer API: [https://api.nereo.io/?utm_source=github&utm_medium=llms&utm_campaign=oss_nano_banana_3](https://api.nereo.io/?utm_source=github&utm_medium=llms&utm_campaign=oss_nano_banana_3)

---

## Step 3: Read Prompts Programmatically (`data/cases.json`)

Each entry in [`data/cases.json`](data/cases.json) includes:
- `id`, `title`, `category`, `model`
- `prompt`: complete copy-ready prompt text
- `placeholders`: list of customizable template variables (`{{VAR}}`)
- `media_local`: relative path to compressed WebP preview (`<=960px`, `<=250KB`)
- `author_handle` & `tweet_url`: original creator attribution
