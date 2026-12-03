---
name: web-design-mockups
description: Image-first design for websites and brands - generate per-section website design comps, analyze them and build faithful frontend from them (image-to-code), and generate brand-kit boards (logo concept, construction, color, type, applications). Use when a harness with native image generation (for example Codex image_gen) should explore visual directions before code, when the user asks for website mockups, section comps, "design it as images first", a brand kit, logo concepts or an identity board. Plugs into the web-design skill's image flow (codex.md) and keeps its approval gates.
license: MIT (taste-skill). See NOTICE.md.
---

# Web design mockups (image-first)

Generated images as the design source: direction mocks, section comps, brand boards, then faithful code. This skill extends `web-design`'s image flow (`reference/codex.md` in that skill); it never replaces its gates.

## Needs native image generation

These flows need an image tool built into the harness (for example Codex `image_gen`, or an equivalent MCP image tool). Without one, say in one line that the image step is skipped and continue with `web-design` from the brief. Don't ask the user to install APIs or tools. Claude Code without an image tool falls in this case.

## Reference map

| File | Use it for |
|---|---|
| `reference/section-comps.md` | Generating website comps: the two phases (direction mocks, then one image per section), dials, variation engine, composition anchors, background modes, hero rules, anti-slop, consistency, clarity check |
| `reference/image-to-code.md` | Turning approved comps into code: order of work, detail images instead of crops, analysis checklist, mapping extracted values to tokens, faithful build, anti-drift |
| `reference/brandkit.md` | Brand-kit and logo concept boards: strategy, logo methods, 3 × 3 board, visual modes, legal limits |

## Where each step sits in web-design's flow

1. `shape` brief confirmed.
2. `codex.md` Step A: direction questions. **If the brand identity is open**, offer a brand board (`brandkit.md`) here.
3. `codex.md` Step B: palette confirmed.
4. `codex.md` Step C: 1-3 direction mocks (`section-comps.md` Phase A). Step D: one approved.
5. Section comps for the approved direction (`section-comps.md` Phase B; on by default, explicit opt-out only), then a light confirm.
6. Analysis and extraction (`image-to-code.md`).
7. `codex.md` Steps E-F: fidelity inventory, asset production.
8. `craft.md`: build, then iterate against the comps.

Every stop in `web-design` stays a stop here. The source skills' "don't ask follow-up questions" is overridden by those gates.

## Precedence

The user's brief → `web-design` (SKILL.md, its references, `codex.md` gates) → this skill → `web-design-styles` / `web-design-references` as referenced. A generated comp never overrides a `web-design` rule; conflicts in a comp are fixed in code and reported.
