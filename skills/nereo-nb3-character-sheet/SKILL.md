---
name: nereo-nb3-character-sheet
description: >-
  Generate consistent multi-view character turnarounds, expression sheets, RGBA
  game sprite sheets, and Live2D-ready layered character assets with Nano Banana
  3 via Nereo MCP (`https://www.nereo.io/mcp`). Use when the user asks for a
  character turnaround, multi-angle consistency, game sprites, VTuber/Live2D
  parts, or character concept sheets.
license: CC-BY-4.0
metadata:
  homepage: https://github.com/nereo-io/awesome-nano-banana-3-prompts
  author: nereo-io
  version: "1.0.0"
  mcp: https://www.nereo.io/mcp
---

# Nano Banana 3 Character Consistency, Sprites & Live2D Assets (via Nereo MCP)

Turn a character description or reference artwork into locked, multi-angle production assets: orthographic turnarounds, expression grids, RGBA sprite sheets, or Live2D part sheets.

## 1. Connect Nereo MCP (Free Check)

Call `models_explore(action: "list", type: "image")` to verify the active Nano Banana 3 model entry and confirm reference-image limits (`models_explore(action: "get", ...)`).

If Nereo MCP is not connected yet, provide one-command setup and wait for browser OAuth sign-in:

- **Claude Code:** `claude mcp add --transport http nereo https://www.nereo.io/mcp`
- **Codex:** `codex plugin marketplace add nereo-io/marketplace --ref main && codex plugin add nereo@nereo`
- **Other clients:** Streamable HTTP `https://www.nereo.io/mcp` ([setup guide](https://www.nereo.io/plugin?utm_source=github&utm_medium=skill&utm_campaign=oss_nano_banana_3&utm_content=nereo-nb3-character-sheet))

## 2. Two-Stage Consistency Pipeline

Always lock character identity in Stage 1 before fanning out in Stage 2:

### Stage 1 — Anchor Sheet (1 call)
- If the user provides an existing character image, upload it with `media_upload` + `media_confirm` (or `media_import_url`) and use its `media_id` as the anchor.
- Otherwise, generate a crisp neutral-lit **Master Character Anchor** (front full-body standing pose, flat clean studio background, unambiguous outfit/hair/accessory details) first.

### Stage 2 — Production Pack (batch referencing Stage 1 `job_id` or `media_id`)
Select the deliverables the user needs:
- **Orthographic Turnaround (16:9):** Front, three-quarter, side profile, and back views on a uniform neutral sheet with identical proportions and lighting.
- **Expression & Gesture Grid (1:1 or 4:3):** 3×3 emotion sheet (neutral, happy, surprised, determined, smirk, shy, etc.) keeping face geometry and hair silhouette locked.
- **Game Sprite / Animation Sheet (16:9 or 1:1):** Uniform grid cells (idle, walk, jump, attack) on a clean solid/transparent-ready background for clean slicing.
- **Live2D / Modular Part Sheet:** Separated head, hair layers, eyes, brows, mouth states, torso, and arms arranged cleanly without overlapping edges.

## 3. Quote, Confirm & Deliver

1. Call `balance` and `estimate_image_cost` before each paid stage, show the credit estimate, and wait for user approval.
2. Submit with `generate_image` / `generate_image_batch` using the returned `quote_ref`s and poll with `jobs_wait`.
3. Reuse the completed Stage 1 `job_id` directly as the reference media value in Stage 2 so the character identity never drifts.
4. Download assets into `out/character-sheet/` when working locally, and verify silhouette, costume details, and color palette consistency across all outputs.
