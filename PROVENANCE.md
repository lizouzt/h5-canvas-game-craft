# Inherited handbook provenance

## Upstream Historical Notice (Verbatim Archive — not applicable to this standalone skill)

Source: [higgsfield-ai/skills](https://github.com/higgsfield-ai/skills).

> Ported from the Higgsfield Websites handbook (MIT); see [LICENSE-HIGGSFIELD](LICENSE-HIGGSFIELD). Upstream measurements and dated experiments below describe that reference environment, not OpenMotion verification.

> OpenMotion execution mapping: read `references/game-flow.md`. Media generation uses `openmotion_media_use` discovery and `openmotion_assets_use` generation under the `openmotion-media` provider order and consent rules; upstream model names, CLI flags and helper scripts were replaced with discovered OpenDesign models, in-code post-processing and Web Audio synthesis. 3D uses `templates/game-kits/characters/` or procedural Three.js; no Blender or Python helper is bundled or required. Dated measurements and historical costs are upstream evidence only.

> `references/game-playable-ad.md`, `references/game-brief.md`, `references/game-gates.md`, `references/game-3c-modules.md`, `references/game-feel-craft.md`, `references/game-lookup.md`, and `references/game-original-remake.md` were written independently for OpenMotion; they are original texts and contracts, not ports.

---

## Standalone Extraction & Adaptation Notes (2026-12-26)

- **Extraction Date**: 2026-12-26
- **Source**: Local OpenGame repository (`opengame-main/skills/openmotion-game/`), Apache License 2.0 (see [LICENSE](LICENSE)); upstream Higgsfield handbook portions remain under the MIT License (see [LICENSE-HIGGSFIELD](LICENSE-HIGGSFIELD)).
- **Scope & Modifications**:
  - Extracted and rewritten into a standalone pure-frontend skill (`h5-canvas-game-craft`) tailored for `Vite + TypeScript + Canvas 2D / SVG + Web Audio` casual H5 games and sensory/interactive toys.
  - Removed all MCP tool/resource bindings, studio project/template file contracts, external/cloud multimodal generation workflows, automated recording/screenshot pipelines, and third-party platform publishing guides.
  - Retained and adapted core engineering craft benchmarks: proportional feel/hit-stop/shake standards (`references/feel-craft.md`), Web Audio procedural synthesis and loudness management (`references/audio.md`), Canvas 2D procedural animation math (`references/procedural-anim.md`), touch/pointer/keyboard 3C input hygiene (`references/input-3c.md`), visual hierarchy and UI guidelines (`references/visual-ui.md`), two-tier quality gates (`references/quality-gates.md`), and subjective review rubric (`references/review-rubric.md`).
  - Incorporated mobile portrait ergonomics and stress-test personas extracted from `references/game-portrait-minigame.md` while discarding platform/monetization coupling.
