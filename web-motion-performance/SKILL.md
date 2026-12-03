---
name: web-motion-performance
description: Motion performance and accessibility under web-design - tiered prefers-reduced-motion (keep meaning, drop vestibular travel), compositor-only animation (transform/opacity, FLIP, thrashing, will-change), GSAP performance (quickTo, stagger, ScrollTrigger hygiene), and profiling/audit checklists. Use when fixing jank, gating reduced motion, optimizing GSAP or CSS animation FPS, auditing vestibular risk, or verifying WCAG 2.3.3 / 2.2.2 motion. Not for UI recipes (`web-motion-ui`) or scroll-timeline construction (`web-motion-scroll`).
license: MIT (web-animation-skills, gsap-skills). See NOTICE.md.
---

# Web motion performance

Deep reference for **fast** and **accessible** motion. Extends `web-design` (Motion rules, `taste-rules.md` Section 7.A) and delivers the tiered reduced-motion approach that `web-design-references/reference/accessibility.md` Section 7 points here for. It does not replace UI recipes (`web-motion-ui`) or scroll-timeline construction (`web-motion-scroll`).

## Reference map

| File | Use it for |
|---|---|
| `reference/reduced-motion.md` | Three-tier `prefers-reduced-motion` model, CSS/JS gating, GSAP/Framer/Lenis patterns, WCAG 2.3.3 / 2.2.2, marquee pause |
| `reference/compositor.md` | Property cost sheet, transform/opacity equivalents, FLIP, height expand, cheap shadows, read/write batching, `will-change` |
| `reference/gsap.md` | GSAP-specific perf (`quickTo`, stagger, pin/scrub, refresh, cleanup) |
| `reference/audit.md` | Tier classification checklist, DevTools profiling, verify both motion paths |

## How to use

1. Confirm `web-design` motion dial and bans still apply (ease-out family, no bounce/elastic CSS, no `window` scroll listeners, content visible by default).
2. **Shipping or fixing reduced motion:** `reduced-motion.md` first. Classify every animation into Tier 1 / 2 / 3. Never apply a global `* { animation-duration: 0.01ms !important }` kill switch.
3. **Fixing jank / 60fps:** `compositor.md`. Map expensive properties to compositor equivalents; use FLIP or grid rows when size must change.
4. **GSAP hot paths:** `gsap.md` after the compositor rules.
5. **Review / audit:** `audit.md` (tier table + Performance panel proof).

## Precedence

The user's brief → `web-design` (SKILL.md, then its references, including `taste-rules.md` Section 7) → `web-design-references` accessibility Section 7 / performance.md for site-wide vitals → this skill → `web-motion-ui` / `web-motion-scroll` when recipes or scroll timelines are needed.

This skill may override a `web-design` default **only where a reference file says so explicitly** (**[merged]**), and only for motion performance / reduced-motion mechanics. The complete list:

- **Tiered reduced motion is mandatory:** keep opacity/color/focus/loaders; drop or replace large travel. **[merged]** Explicit ban on the global `*` duration nuke (aligns with `web-design-references` accessibility Section 7; supersedes the source skills' "global safety net").
- **Accordion / collapse height:** short `grid-template-rows` / `interpolate-size` animation remains tolerated (same carve-out as `web-motion-ui`); under `reduce`, collapse to instant open/close (no travel).
- **Premium materials:** `filter` / `clip-path` / `mask` / blur may animate when they stay smooth (`taste-rules` 7.A); prefer opacity cross-fades over animating blur radius.

Everything else in `web-design` still applies: no layout-property animation for movement, `will-change` only while actively animating, no scroll-listener animation drivers, reduced motion on every non-essential effect.
