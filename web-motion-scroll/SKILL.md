---
name: web-motion-scroll
description: Scroll-driven pages and timelines under web-design - GSAP core and timelines, ScrollTrigger pin/scrub/horizontal patterns, scroll-relevant plugins and utils, optional Lenis or Locomotive sync, and scroll-craft journey/grammar/device production with verify harness. Use when building pinned sections, scrubbed stories, horizontal panels, scrollytelling landing pages, dimensional heroes, or syncing smooth scroll with ScrollTrigger. Not for small UI transitions (`web-motion-ui`) or motion performance deep-dives (`web-motion-performance`).
license: MIT (gsap-skills, scroll-craft, web-animation-skills, claudedesignskills). See NOTICE.md.
---

# Web scroll motion

Deep reference for scroll-driven pages. Extends `web-design` (Motion rules, `taste-rules.md` Section 7 pinned-scroll patterns). Prefer native scroll. Use GSAP ScrollTrigger for pin/scrub/timelines. The scroll-craft engine and production flow are optional for cinematic marketing pages.

## Reference map

| File | Use it for |
|---|---|
| `reference/core.md` | GSAP tweens, timelines, easings (constrained), `matchMedia` / reduced motion, defaults |
| `reference/scrolltrigger.md` | Register, pin, scrub, batch, horizontal/`containerAnimation`, refresh, cleanup, cookbook |
| `reference/plugins-utils.md` | ScrollTo, SplitText, Flip, Observer, other plugins; `gsap.utils` helpers |
| `reference/smooth-scroll.md` | When (not) to add Lenis/Locomotive; one-loop sync; reduced-motion gate |
| `reference/craft.md` | Brief, journey, feeling curve, grammars, signature move, fingerprint gate (the flow) |
| `reference/uniqueness.md` | The eight page grammars in full, signature move, fingerprint gate, aesthetic range |
| `reference/feel.md` | Feeling curve with worked examples, the peak, tell-someone test, pacing, feel check |
| `reference/approved-collection.md` | The seven-point approved-site evidence standard |
| `reference/devices.md` | Act device kit (`scrub`, `pin`, `pan`, `reveal`, …) and composition rules |
| `reference/worldflight.md` | Continuous-world mode (one fixed stage, seams, spacer) |
| `reference/hero-depth.md` | Dimensional layered heroes (planes, alpha, mobile art direction) |
| `reference/taste.md` | Spacing, type, colour, text-over-media, motion floor for scroll pages |
| `reference/worlds.md` | Photographic world preambles for asset generation |
| `reference/assets.md` | Encode/scrub pipeline; **kie.ai paid opt-in** labeled clearly |
| `reference/verify.md` | Contact-sheet harness, dead scroll, contrast, phone diagnostics |

Also shipped: `engine/` (scrollcraft.js/css), `scripts/` (doctor, shoot, encode, …), `templates/`, `examples/`.

## How to use

1. Confirm `web-design` register and `MOTION_INTENSITY`. Scroll choreography belongs at 8–10; product UI stays in `web-motion-ui`.
2. **GSAP implementation:** `core.md` → `scrolltrigger.md`. Add `plugins-utils.md` only for the plugin you need. Prefer native document scroll.
3. **Smooth scroll:** only when the brief earns cinematic inertia. Read `smooth-scroll.md` first. Never invent `window` scroll listeners for animation progress.
4. **Cinematic landing / scrollytelling:** `craft.md` (brief → grammar → curve → score) then `devices.md` / `hero-depth.md` / `taste.md`. Copy `engine/` into the build; do not edit the engine for bespoke behaviour.
5. **Assets:** prefer user photography. `scripts/kie.mjs` is **paid API opt-in only** (`assets.md`).
6. **Ship gate:** reduced-motion path, pin `start: "top top"`, cleanup on unmount, then `verify.md` when using the craft harness.

## Precedence

The user's brief → `web-design` (SKILL.md, then references, including `taste-rules.md` §7 and Motion rules) → this skill → `web-motion-ui` for non-scroll UI chrome → `web-design-styles` / `web-design-references` when materials or a11y facts are needed.

This skill may override a `web-design` default **only where a reference file says so explicitly** (**[merged]**), and only for scroll-driven pages. The complete list:

- **Pin start:** always `start: "top top"` for pinned sections (aligns with `taste-rules.md`; ScrollTrigger's pin default). **[merged]** with official GSAP examples that sometimes use other starts for non-pin triggers.
- **Native scroll first:** Lenis/Locomotive are opt-in for high `MOTION_INTENSITY` brand pages; disabled under `prefers-reduced-motion`. Document scroll remains the default.
- **Scroll-craft device kit / engine:** when building a craft-style page, use `data-sc-*` + `engine/`; bespoke behaviour stays in page-local JS, not engine forks.
- **Scrub easings:** scrubbed tweens use `ease: "none"` (scroll is the timing function).

Everything else in `web-design` still applies: no `window` scroll listeners for animation, no bounce/elastic CSS or GSAP easings for UI, reveals enhance content that is visible by default, no custom cursors, glass only per `web-design-styles` `glass.md`, reduced motion mandatory (tiered; `web-motion-performance` owns depth), fonts via `web-design` `brand.md` (not Outfit/Inter defaults from older sources).

`gsap-performance` belongs to `web-motion-performance`. Do not recreate `gsap-react`; use framework-agnostic `gsap.context()` / cleanup patterns in `scrolltrigger.md`.
