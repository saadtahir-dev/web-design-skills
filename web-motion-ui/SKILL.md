---
name: web-motion-ui
description: Interface motion and small interactions under web-design - decide whether to animate, build UI transitions (buttons, menus, toasts, drawers, accordions), gesture and spring motion, micro-interaction patterns, and review or audit existing animation. Use when adding hover/press feedback, enter/exit transitions, drag/swipe/sheet physics, polishing UI feel, reviewing motion in a diff, or auditing a codebase's animations. Not for scroll-timeline pages (`web-motion-scroll`) or motion performance deep-dives (`web-motion-performance`).
license: MIT (emilkowalski/skills, web-animation-skills, claudedesignskills). See NOTICE.md.
---

# Web interface motion

Deep reference for purposeful UI motion. Extends `web-design` (Motion rules, `reference/animate.md`, `taste-rules.md` Section 7). It does not replace those files: run `/web-design animate` for the command flow; load this skill when you need the decision tables, recipes, gesture physics, pattern catalog, or a motion review/audit.

## Reference map

| File | Use it for |
|---|---|
| `reference/decision.md` | Frequency gate, purpose, tool pick, easing/duration tokens, springs scope, never-ship list |
| `reference/recipes.md` | Ready-to-build CSS/WAAPI recipes (press, popover, tooltip, modal, drawer, toast, accordion, stagger, hold, tab clip, scroll reveal, drag, blur mask) |
| `reference/gestures.md` | Fluid gesture principles (1:1 tracking, interruptibility, velocity handoff, momentum projection, rubber-banding, Apple spring defaults) |
| `reference/catalog.md` | Curated micro-interaction patterns (buttons, forms, loading, nav, toggles, cards, modals, toasts) plus Motion/React notes |
| `reference/review.md` | Diff review standards, codebase audit workflow, plan template, opportunity hunt |
| `reference/vocabulary.md` | Name a motion effect from a vague description (glossary) |

## How to use

1. Confirm `web-design` has set the register and motion dial (`MOTION_INTENSITY`). Product UI stays in the 100-250ms band; brand pages may use a longer marketing beat once.
2. **Building new motion:** `decision.md` Steps 1-2 first (often the answer is no animation). Then pick a recipe from `recipes.md`, or a pattern from `catalog.md`. Gesture-driven work also loads `gestures.md`.
3. **Reviewing a diff:** `review.md` Part A (findings table + verdict).
4. **Auditing a codebase:** `review.md` Part B (recon → audit → plans). Read-only; do not apply fixes in the audit pass.
5. **Finding places that should animate:** `review.md` Part C (gate + hunt + rejected list). Cap 5–7 suggestions.
6. **Naming an effect:** `vocabulary.md`.
7. Always ship reduced-motion and hover gating with the animation (`decision.md` Section 7). Tiered reduced motion (keep meaning, drop large movement), not a global kill switch. Details deepen in `web-motion-performance`.

## Precedence

The user's brief → `web-design` (SKILL.md, then its references, including `animate.md` and `taste-rules.md`) → this skill → `web-design-styles` / `web-design-references` when materials or a11y facts are needed.

This skill may override a `web-design` default **only where a reference file says so explicitly** (**[merged]**), and only for interface motion. The complete list:

- **Easing tokens for UI interactions:** prefer the strong custom curves in `decision.md` (`--ease-out`, `--ease-in-out`, `--ease-drawer`) over bare CSS `ease-out`. They stay in the exponential ease-out family; bounce/elastic CSS easings remain banned.
- **Springs:** allowed for gesture-driven, interruptible, or decorative mouse-tracking motion (`decision.md` Section 5; aligns with web-design MERGE-LOG C15). Critically damped by default; visible bounce only when the gesture carried momentum.
- **Accordion height:** animating measured `height` (or `interpolate-size` / `grid-template-rows`) is tolerated for collapse panels only; keep the duration short (`recipes.md`).
- **Toast timing:** toasts may use the Sonner-style `400ms ease` enter/exit for personality (`recipes.md`; MERGE-LOG I13). Other UI chrome stays in the ease-out family under 300ms.
- **Hover scale cap:** UI hover scale ≤ 1.03; marketing media zoom ≤ 1.05; always behind `@media (hover: hover) and (pointer: fine)`.

Everything else in `web-design` still applies: no uniform section-entrance reflex, reveals enhance visible content, no `window` scroll listeners, no custom cursors, glass only per `web-design-styles` `glass.md`, reduced motion mandatory.
