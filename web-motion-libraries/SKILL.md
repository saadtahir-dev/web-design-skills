---
name: web-motion-libraries
description: Animation library cookbook under web-design - pick and wire SVG motion, page transitions (View Transitions first), Lottie, Rive, anime.js, Motion/Framer, React Spring, ASCII effects, and React animated component kits. Use when choosing a lib, integrating Lottie/Rive/SVG draw-on, route transitions, anime timelines, or Magic UI / React Bits. Not for GSAP scroll timelines (`web-motion-scroll`) or motion a11y/perf deep-dives (`web-motion-performance`).
license: MIT (web-animation-skills, claudedesignskills). See NOTICE.md.
---

# Web animation libraries

Cookbook for third-party animation libraries. Extends `web-design` (Motion rules, `taste-rules.md` Section 7) and `web-motion-ui` (UI recipes). Run `/web-design animate` for the command flow; load this skill when you need a library pick or integration pattern.

## Reference map

| File | Use it for |
|---|---|
| `reference/choose.md` | Library picker, React-only flags, engine-mixing ban, when not to reach for a lib |
| `reference/svg.md` | Stroke draw-on, morph, motion-path, SMIL/CSS/GSAP/Flubber, SVGO |
| `reference/page-transitions.md` | **View Transitions API first** (Astro/native), Barba for MPA AJAX, Motion AnimatePresence + FrozenRouter for React/Next |
| `reference/lottie.md` | dotLottie / lottie-web, segments, theming, AE export checklist |
| `reference/rive.md` | State machines, inputs, ViewModels, React runtime |
| `reference/animejs.md` | anime.js timelines, stagger, SVG helpers (framework-agnostic) |
| `reference/motion.md` | Motion / Framer Motion (**React**): variants, gestures, layout, AnimatePresence |
| `reference/springs.md` | React Spring + Popmotion (**React**): physics configs, trails, transitions |
| `reference/components.md` | Magic UI + React Bits (**React**): install, gates vs `web-design` bans |
| `reference/ascii.md` | ASCII fields, image/video→ASCII, AsciiEffect, terminal; `scripts/img-to-ascii.mjs` |

## How to use

1. Confirm `web-design` register and `MOTION_INTENSITY`. Prefer CSS / WAAPI / recipes in `web-motion-ui` before adding a library.
2. Open `choose.md`. Pick one engine for the element tree. Mark React-only libs only for React projects.
3. Load the matching reference. Ship reduced-motion with every integration.
4. Page transitions: start with View Transitions (`page-transitions.md`). Barba and Motion route wrappers are fallbacks.
5. Do not mix GSAP and Motion on the same element tree (`taste-rules.md` Section 7).

## Current APIs and demo helpers **[added]**

Library APIs change faster than this skill (anime.js v3 → v4, `rive-react` → `@rive-app/react-canvas`). Before writing integration code, check the installed major version and fetch current docs (the `context7` docs tool when available, or the library's site). For standalone demo verification, `web-design-styles/scripts/` ships `seek-shot.sh` and `contact-sheet.sh`.

## Precedence

The user's brief → `web-design` (SKILL.md, `animate.md`, `taste-rules.md`) → `web-motion-ui` for UI micro-motion → this skill → `web-motion-scroll` (GSAP scroll) / `web-motion-performance` (perf + a11y) when referenced.

This skill may override a `web-design` default **only where a reference says so explicitly** (**[merged]**). Complete list:

- **Page transitions default to View Transitions API** (native / Astro / `next-view-transitions`), not Barba or Framer-first. **[merged]**
- **Springs:** allowed for gesture-driven or interruptible motion (aligns with `web-motion-ui` and MERGE-LOG C15). Critically damped by default; visible bounce only when the gesture carried momentum. CSS bounce/elastic easings remain banned.
- **Hover scale:** UI ≤ 1.03; marketing media ≤ 1.05; behind `@media (hover: hover) and (pointer: fine)` (from `web-motion-ui`).
- **Scroll driving:** no `window` scroll listeners. Use IntersectionObserver, CSS scroll-driven animations, GSAP ScrollTrigger (`web-motion-scroll`), or Motion `whileInView` / spring `useInView`.

Everything else in `web-design` still applies: no uniform section-entrance reflex, reveals enhance visible content, max one marquee, no custom cursors, glass only per `web-design-styles`.
