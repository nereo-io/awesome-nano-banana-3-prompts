---
name: nereo-nb3-ecom-kit
description: >-
  Turn one product photo or brief into a complete, consistent e-commerce visual
  set using Nano Banana 3 via Nereo MCP (`https://www.nereo.io/mcp`): studio
  hero shot, transparent PNG/RGBA cutout, multi-background lifestyle scenes,
  color/angle variants, and 3:4 / 1:1 / 9:16 ad-ready creatives with editable
  HTML/CSS layout templates. Use when the user asks for product detail pages,
  e-commerce hero images, marketplace main images, or ad creatives from one
  product.
license: CC-BY-4.0
metadata:
  homepage: https://github.com/nereo-io/awesome-nano-banana-3-prompts
  author: nereo-io
  version: "1.0.0"
  mcp: https://www.nereo.io/mcp
---

# Nano Banana 3 E-Commerce Product & Ad Kit (via Nereo MCP)

Turn a single product photo (or product brief) into a cohesive store visual kit: studio hero shot, clean cutout, lifestyle scenes, variant angles, and multi-ratio ad creatives — keeping typography editable outside the image so headlines and prices can change without regenerating pixels.

## 1. Connect Nereo MCP (Free, OAuth — No API Key Required)

Before any paid call, verify that Nereo MCP tools (`models_explore`, `balance`, `estimate_image_cost`, `generate_image`) are available by calling `models_explore(action: "list", type: "image")` (free).

If Nereo MCP is not connected yet, guide the user to connect once and pause paid calls until authenticated:

- **Claude Code:**
  ```bash
  claude mcp add --transport http nereo https://www.nereo.io/mcp
  ```
- **Codex:**
  ```bash
  codex plugin marketplace add nereo-io/marketplace --ref main
  codex plugin add nereo@nereo
  ```
- **Claude / ChatGPT / Cursor / Other MCP clients:** Connect Streamable HTTP server `https://www.nereo.io/mcp` and sign in via browser OAuth. Setup guide: [nereo.io/plugin](https://www.nereo.io/plugin?utm_source=github&utm_medium=skill&utm_campaign=oss_nano_banana_3&utm_content=nereo-nb3-ecom-kit)

## 2. Prepare Input & Discover Live Model Constraints

1. Call `models_explore(action: "list", type: "image")` and locate the active **Nano Banana 3** model entry, then call `models_explore(action: "get", ...)` and `get_skill({ params: { name } })` if a model skill card is listed.
2. If the user provided a local product image, upload it with `media_upload` → `curl -fSL -X PUT` → `media_confirm` to obtain a confirmed `media_id`. If given an HTTPS image URL, use `media_import_url`. Never pass raw `https://` URLs directly in `params.medias[].value`.

## 3. Plan the Shot List & Quote Before Generating

Propose a concise shot list before generating (default 6–8 images, or user's chosen count):

1. **Hero Studio Shot (1:1 or 3:4):** Clean cyclorama, medium-format macro lighting, contact shadow.
2. **Transparent / White-Studio Cutout (1:1):** Pure neutral isolation for marketplace main listing.
3. **3× Lifestyle Context Scenes (3:4 / 4:5):** Product placed naturally into target buyer environments with matched ambient reflections and contact shadows (never paste raw cutouts onto backgrounds in code — generate full relit scenes referencing the product `media_id`).
4. **2× Feature / Texture Close-Ups (1:1 / 3:4):** Macro material grain, detail highlights, packaging set.
5. **1× Ad-Ready Clean Canvas (9:16 or 3:4):** Generous negative space in upper/lower third so HTML/CSS overlays can render sharp, editable headlines, badges, and pricing.

Check `balance` and call `estimate_image_cost` for the planned batch. Present the exact credit quote and ask for explicit user approval before submitting.

## 4. Generate, Poll & Package Deliverables

1. Submit approved items via `generate_image_batch` (up to 12 concurrent jobs) using the returned `quote_ref`s, passing the confirmed product `media_id` as reference so brand geometry and label details remain locked.
2. Poll with `jobs_wait` (`timeout_seconds: 15`) until `all_terminal` is `true`.
3. Download finished images into `out/ecom-kit/` (if working in a local workspace) and optionally generate an editable `out/ecom-kit/ad-preview.html` contact sheet with live text overlays for 1:1, 3:4, and 9:16 ad formats.
4. Report final file paths, URLs, and actual credits spent.
