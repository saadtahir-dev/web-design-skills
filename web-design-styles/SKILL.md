---
name: web-design-styles
description: Use when a website or interface should follow a named visual style - editorial minimalism (document-style, monochrome, hairlines, spot pastels), industrial brutalism (Swiss print or CRT terminal, rigid grids, raw type, hazard red), or a glass material (frosted / liquid glass nav bars, overlays, modals, refraction, reduced-transparency fallbacks). Triggers include "minimalist", "Notion-like", "clean editorial", "brutalist", "Swiss", "terminal / HUD look", "glassmorphism", "frosted glass", "liquid glass". Works under the web-design skill, which still sets direction and quality rules.
license: MIT (taste-skill, web-animation-skills). See NOTICE.md.
---

# Web visual styles

Style presets for when the brief names one of these looks, or when `web-design`'s `shape` step chooses one as the lane. A style decides palette, type shape, components, texture and motion feel. It does **not** replace `web-design`: that skill's setup, absolute bans, contrast rules, states, imagery rules and pre-flight still apply.

`SKILL_DIR` means the folder containing this file.

## Reference map

| File | Use it for |
|---|---|
| `reference/minimalist.md` | Editorial minimalism: document-style, monochrome + spot pastels, hairline structure, quiet motion |
| `reference/industrial-brutalist.md` | Industrial brutalism: Swiss print (light) or tactical terminal (dark), rigid grid, raw type |
| `reference/glass.md` | Glass material: frosted and liquid glass, where it's allowed, motion, performance, accessibility, verification |
| `scripts/` | `seek-shot.sh` and `contact-sheet.sh` for verifying standalone demos (see `scripts/README.md`) |

## How to use

1. **Run `web-design` first** (or confirm it already ran): register, scene sentence, color strategy, Design Read. If `web-design` isn't installed, tell the user these styles depend on it.
2. **Choose a style only for a reason.** Each style file opens with "Fits", "Wrong for" and a lane warning. Minimalism and brutalism are both well-worn aesthetic lanes; picking one by reflex fails `web-design`'s category-reflex check. Write one sentence on why this brand is this style.
3. **One page style per project.** Minimalism and brutalism never mix.
4. **Glass is a material,** not a page style. It may be added to a minimalist page or a page with no named style, on the navigation layer, overlays (modal, sheet, menu) and controls over media only. Never on content (including hero panels) and never with brutalism.
5. **Load only the file(s) for the chosen style,** follow its build order, then run `web-design`'s pre-flight.

### Compatibility

| | Minimalist | Brutalist | Glass |
|---|---|---|---|
| **Minimalist** | - | never | nav / overlays / controls over media |
| **Brutalist** | never | - | never |
| **Glass** | nav / overlays / controls over media | never | - |

## Precedence

The user's brief wins over everything. Below it, `web-design` (SKILL.md, then its references) wins over the style file, with one exception: a style may override a `web-design` default **only where its file says so explicitly**, and only while that style is the chosen one. The complete list:
- **Brutalist:** display type above the 6rem ceiling for ≤ 3-word or numeral graphics; tracking tighter than -0.04em only on heavy uppercase display proven by screenshot; uppercase structural headers and labels; monospace as a primary face; `steps()` timing instead of ease-out curves.
- **Glass:** grain scoped to the glass element instead of a fixed page overlay.

Everything else, including contrast, states, reduced motion, no fake data and no div-based fake screenshots, applies to every style.
