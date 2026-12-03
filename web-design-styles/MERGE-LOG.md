# Merge log: web-design-styles (`web-design-styles`, fixed visual styles)

How this skill was built. Records what each source contributed, every conflict (with each other and with the installed `web-design` skill from `web-design`), how it was resolved, and what was dropped. Status: **released 2026-12-03.**

## Sources (all three ranked skills of `web-design-styles`)

| Rank | Source | Location | Size | License |
|---|---|---|---|---|
| 1 | minimalist-ui | `minimalist-ui` (Leonxlnx/taste-skill `skills/minimalist-skill`) | 85 lines | MIT |
| 2 | glassmorphism | `glassmorphism` (iart-ai/web-animation-skills `skills/glassmorphism`): SKILL.md 177 lines, `references/glass-recipes.md` 242 lines, empty README.md | 419 lines | MIT |
| 3 | industrial-brutalist-ui | `industrial-brutalist-ui` (taste-skill `skills/brutalist-skill`) | 92 lines | MIT |

## Structure decision

The three sources are three different looks, not three views of one topic, so they stay as three reference files behind one router SKILL.md (same pattern as `web-design`). Glass is treated as a **material** that can join a page style, because the sources themselves differ: minimalism allows "subtle navbar blurs", brutalism bans translucency.

Each style is written to sit **under** `web-design`. Rules `web-design` already holds were removed from the style files instead of repeated (bans on buzzwords, placeholder names, layout-property animation, scroll listeners).

## Where each source went

| Source content | Destination |
|---|---|
| minimalist-ui (all sections) | `reference/minimalist.md` |
| industrial-brutalist-ui (all sections) | `reference/industrial-brutalist.md` |
| glassmorphism SKILL.md + glass-recipes.md (deduplicated: base, edge ring, grain, motion, liquid glass, performance, accessibility, harness) | `reference/glass.md` |
| glassmorphism's `scripts/seek-shot.sh`, `scripts/contact-sheet.sh` (referenced by the source but never installed with it; taken from the repo root) | `scripts/` unchanged |
| New: style selection, compatibility matrix, precedence and the override list | `SKILL.md` |

## Conflicts and resolutions

### With web-design

| # | Style | Conflict | Resolution |
|---|---|---|---|
| S1 | minimalist | Suggests Newsreader, Playfair Display, Instrument Serif (all on `brand.md` reject list) | Font names removed; the type *system* kept (sans + optional serif + optional mono); fonts chosen via `brand.md`. |
| S2 | minimalist | Warm bone backgrounds `#F7F6F3`, `#FBFBFA` sit in `web-design`'s banned cream band | White or chroma-0 off-white, or a hair toward the brand hue. |
| S3 | minimalist | Every major block gets a scroll entry; every list staggers | One orchestrated entrance; staggers only within an ordered group (`web-design` C3). |
| S4 | minimalist | Every section must have ambient depth (image, light spot, pattern) | Optional; plain white space is valid in this style (`web-design` C14). |
| S5 | minimalist | Faux-OS window chrome to "mock up software" | Frame allowed only around a real screenshot or real component; div-built fake UI stays banned. |
| S6 | minimalist | picsum placeholders | Real or verified images (`web-design` C10). |
| S7 | minimalist | Bans Lucide / Feather / Heroicons outright | Project's existing icon set wins (`web-design` C9); bans become greenfield guidance. |
| S8 | brutalist | Suggests Inter, IBM Plex Mono, Space Mono, Playfair (reject list) | Allowed only when the brief literally requires the lane (`brand.md` exception); non-reflex candidates listed first. |
| S9 | brutalist | Display up to 15rem | Override allowed only for ≤ 3-word or numeral graphics, with mandatory overflow test; real headings readable on mobile. |
| S10 | brutalist | Tracking to -0.06em | `web-design` floor -0.04em kept; tighter only on heavy uppercase proven by screenshot. |
| S11 | brutalist | Paper `#F4F4F0`, `#EAE8E3` near the cream band | Chroma-0 newsprint gray or brand-tinted. |
| S12 | brutalist | Randomized fake telemetry strings (`REV 2.6`, `UNIT / D-01`) to "simulate activity" | Banned unless they carry real information (`web-design` no fake data / no version labels). |
| S13 | brutalist | ®, ©, ™ used as decoration | Banned as decoration: they make legal claims. Not raised by either source; added. |
| S14 | brutalist | Crosshairs at grid intersections | Allowed only on the real grid (`taste-rules.md` bans decorative crosshair lines). |
| S15 | brutalist | "Exclusively uppercase" micro type, including running text | Uppercase for labels; running body copy sentence case (`web-design` no all-caps body). |
| S16 | glass | Frosted cards, sidebars, glass grids, glass heroes | Glass limited to nav layer, overlays and controls over media; never content, hero panels included (`web-design` C4, `design-systems.md` 6, and this collection's "navigation layer only, never content" rule). |
| S17 | glass | `ease` timing | Exponential ease-out (`cubic-bezier(0.16, 1, 0.3, 1)`). |
| S18 | glass | Specular sweep as an infinite ambient loop, animating `left` | Hover or once when an overlay opens, moved with `transform`; no perpetual loop. |
| S19 | glass | Grain per element vs `web-design`'s "grain only on a fixed overlay" | Allowed: scoped to the few (usually fixed) glass elements. Listed as an explicit override. |
| S20 | glass | Fixed navy fallback colors (`#1a1a2e`, `rgba(30,30,50,.85)`) | Page's own surface token (`--surface-solid`), `color-mix` for the `@supports` fallback. |

### Between the styles

| # | Conflict | Resolution |
|---|---|---|
| X1 | Minimalism allows navbar blur; brutalism bans translucency | Glass is a material: nav-only with minimalism, never with brutalism (compatibility matrix in SKILL.md). |
| X2 | Minimalism: soft radius 8-12px; brutalism: zero radius | One page style per project; each style's radius is its shape lock. |

## Additions not in any source

| Addition | Where | Why |
|---|---|---|
| Measured contrast for both styles' color pairs | minimalist 2, brutalist 3 | The sources never checked. Results: minimalist secondary gray `#787774` on white = 4.48:1 (fails 4.5); `#E61919` on paper 4.22:1 and on near-black 4.26:1, `#FF2A2A` on paper 3.39:1 (large text only). Pastel tag pairs pass (4.62-6.26). |
| Brutalist motion (`steps()`, typewriter for one readout, no springs) | brutalist 7.3, marked **[added]** | Source had no motion section; without one, `web-design`'s ease-out default would contradict the style. |
| WCAG 2.3.1 no-flash note; `aria-hidden` for decorative ASCII glyphs | brutalist 5-6 | Accessibility gaps in the source. |
| Keep text out of the refracting layer | glass 5 | `filter` distorts the element's own text. |
| Hover rules wrapped in `@media (hover: hover) and (pointer: fine)` | glass 4 | Avoid sticky hover on touch. |

## Dropped content

| Content | Source | Reason |
|---|---|---|
| Rules duplicated in `web-design` (buzzwords, placeholder names, no layout-property animation, no scroll listeners, `will-change` use) | minimalist | Already enforced by `web-design`. |
| Tailwind class names (`py-24`, `max-w-4xl`, `text-xs`) | minimalist | Rewritten as plain values so it works in any stack. |
| `probe-mp4.sh` | web-animation-skills scripts | Video rendering check; no style here renders video. |
| "Built by iart.ai" promotional footer with tracking link | glass-recipes.md | Advertising, not guidance. Attribution kept in NOTICE.md. |
| Empty `README.md` | glassmorphism | Empty file. |

## Open points: resolved

1. Brutalism **stays**. The skill is a toolkit, not a single-brand kit; the style's "Wrong for" list, lane warning and fake-data / legal-mark bans gate misuse.
2. Hero glass panel **dropped**. The iOS rule applies on the web: nav layer, overlays, controls over media; never content. The perpetual specular loop that only the hero exception justified is gone too.
3. Scripts are an optional harness: `bash -n` passes; not run. First-run Playwright download is noted in `scripts/README.md`. Run them once when a glass demo ships and record it here.

## Review fixes applied

| Finding | Fix |
|---|---|
| Must-fix: SKILL.md said glass + minimalist = "nav bar blur only" while `glass.md` allowed overlays and a hero panel | All three files aligned: minimalist + glass = nav / overlays / controls over media; brutalist + glass = never; hero glass = never |
| Nit: `seek-shot.sh` header described a GSAP `tl.seek` harness | Comment now covers `document.getAnimations()` too (comment only; the script is otherwise unchanged) |
