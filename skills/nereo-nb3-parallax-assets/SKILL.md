---
name: nereo-nb3-parallax-assets
description: >-
  Generate layered 2.5D visual assets (separated foreground, midground,
  background, and transparent RGBA elements) and assemble an interactive
  scroll-driven parallax or relighting web demo using Nano Banana 3 via Nereo
  MCP (`https://www.nereo.io/mcp`). Use when the user asks for a 2.5D parallax
  website, layered visual story, interactive depth poster, or relighting web
  scene.
license: CC-BY-4.0
metadata:
  homepage: https://github.com/nereo-io/awesome-nano-banana-3-prompts
  author: nereo-io
  version: "1.0.0"
  mcp: https://www.nereo.io/mcp
---

# Nano Banana 3 Layered 2.5D & Interactive Web Visuals (via Nereo MCP)

Build scroll-driven 2.5D parallax scenes or interactive lighting web showcases from a single concept or image: Nano Banana 3 produces high-resolution key art and separated depth layers via Nereo MCP, and local HTML/CSS/JS assembles a self-contained interactive preview.

## 1. Verify Nereo MCP Connection (Free)

Call `models_explore(action: "list", type: "image")` to confirm the active Nano Banana 3 model ID and supported resolutions.

If Nereo MCP is not connected yet, provide one-command setup and pause paid calls until signed in:

- **Claude Code:** `claude mcp add --transport http nereo https://www.nereo.io/mcp`
- **Codex:** `codex plugin marketplace add nereo-io/marketplace --ref main && codex plugin add nereo@nereo`
- **Other clients:** Streamable HTTP `https://www.nereo.io/mcp` ([setup guide](https://www.nereo.io/plugin?utm_source=github&utm_medium=skill&utm_campaign=oss_nano_banana_3&utm_content=nereo-nb3-parallax-assets))

## 2. Asset Generation Plan

1. **Master Keyframe (16:9):** Generate (or upload via `media_upload` + `media_confirm`) the cohesive hero scene with clear depth separation (distinct foreground framing, focal hero subject, atmospheric background).
2. **Depth Layer Pass (referencing Master `job_id` / `media_id`):**
   - **Clean Background Plate:** Same lighting and perspective with the foreground/hero removed and occluded space seamlessly inpainted.
   - **Midground / Hero Subject Plate:** Isolated subject with consistent lighting direction and crisp edges for depth parallax.
   - **Foreground Accent Plate (optional):** Framing foliage, mist, sparks, or architectural silhouette moving fastest on scroll/pointer parallax.
   - **Alternate Lighting State (for relighting demos):** Same locked camera angle with lamps off / alternate neon or warm dusk lighting so the web viewer can blend light states smoothly.

## 3. Quote Credits & Generate

1. Check `balance` and call `estimate_image_cost` for the planned calls (typically 3–4 images).
2. Share the exact credit total and wait for user approval before calling `generate_image` / `generate_image_batch`.
3. Poll with `jobs_wait` until `all_terminal: true`, then download the assets into `out/parallax-demo/assets/`.

## 4. Build the Interactive Web Showcase (Local, 0 Credits)

Assemble a zero-dependency `out/parallax-demo/index.html`:
- Smooth pointer + scroll-driven CSS `translate3d` depth layers (`0.15x` background, `0.45x` midground, `0.85x` foreground).
- Clean typography overlay positioned in negative space (never baked into generated imagery).
- If alternate lighting plates were generated, include interactive light-toggle / blend sliders with subtle CSS glow overlays.
- Verify the local page loads all downloaded images cleanly before presenting the result.
