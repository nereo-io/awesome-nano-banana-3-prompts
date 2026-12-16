---
name: nereo-nb3-poster-studio
description: >-
  Design print-sharp 8K posters, magazine covers, retro travel posters,
  typography layouts, and product key visuals with Nano Banana 3 via Nereo MCP
  (`https://www.nereo.io/mcp`). Use when the user asks for a poster, event
  flyer, magazine editorial cover, packaging key visual, or typography-heavy
  graphic design.
license: CC-BY-4.0
metadata:
  homepage: https://github.com/nereo-io/awesome-nano-banana-3-prompts
  author: nereo-io
  version: "1.0.0"
  mcp: https://www.nereo.io/mcp
---

# Nano Banana 3 Typography & Editorial Poster Studio (via Nereo MCP)

Create high-impact posters, magazine covers, and typographic key visuals using Nano Banana 3's crisp text rendering and composition control through Nereo MCP.

## 1. Verify Nereo MCP Connection (Free)

Call `models_explore(action: "list", type: "image")` to verify the Nereo MCP connection and discover the live Nano Banana 3 model ID and supported aspect ratios / resolutions.

If Nereo MCP is not configured yet, offer one-command setup and wait for browser OAuth sign-in:

- **Claude Code:** `claude mcp add --transport http nereo https://www.nereo.io/mcp`
- **Codex:** `codex plugin marketplace add nereo-io/marketplace --ref main && codex plugin add nereo@nereo`
- **All clients:** Connect Streamable HTTP `https://www.nereo.io/mcp` ([setup guide](https://www.nereo.io/plugin?utm_source=github&utm_medium=skill&utm_campaign=oss_nano_banana_3&utm_content=nereo-nb3-poster-studio))

## 2. Structure the Poster Brief Before Prompting

Extract and confirm five essentials with the user (or infer cleanly from their brief):

1. **Exact Copy Hierarchy:** Headline (verbatim in quotes), subheadline, small metadata/date/brand line — never leave placeholder lorem ipsum unless asked.
2. **Visual Archetype:** Swiss modernist grid, mid-century travel lithograph, papercut diorama, luxury magazine cover, bold streetwear campaign, or minimalist tech launch poster.
3. **Color & Material System:** 2–3 anchored palette tones + print/surface texture (matte cotton stock, risograph grain, glossy editorial paper, metallic foil).
4. **Aspect Ratio:** `2:3` or `3:4` for vertical posters, `4:5` for social feed, `9:16` for stories, `16:9` for event banners.
5. **Reference Assets (Optional):** If the user supplied a logo or product photo, upload via `media_upload` + `media_confirm` (or `media_import_url`) and bind its `media_id`.

## 3. Quote Credits & Generate Variants

1. Check `balance` and call `estimate_image_cost` for 2–3 distinct art-direction variations so the user can pick a winner without guessing.
2. Show the credit estimate and wait for explicit approval.
3. Run `generate_image_batch` with the quoted `quote_ref`s and poll with `jobs_wait` until `all_terminal: true`.
4. Inspect generated typography carefully: verify spelling, hierarchy, contrast, and alignment. If any letters drifted, run one targeted reference-edit pass (`generate_image` referencing the winning `job_id`) fixing only the text area while preserving layout and lighting.
5. Deliver final high-resolution URLs and local downloads if requested.
