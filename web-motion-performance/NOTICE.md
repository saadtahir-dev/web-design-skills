# Notice

`web-motion-performance` is a merged skill. It combines and modifies the following works.

## web-animation-skills (accessible-animation, 60fps-animation)
Copyright (c) 2026 iart.ai. MIT License (`licenses/web-animation-skills-MIT.txt`).
https://github.com/iart-ai/web-animation-skills

Skills used: `accessible-animation` (including `references/patterns.md`),
`60fps-animation` (including `references/patterns-and-profiling.md`).

Modified: rewritten into `reference/reduced-motion.md`, `reference/compositor.md`,
and `reference/audit.md`. The sources' global `* { animation-duration: 0.01ms
!important }` (and `0.001ms`) reduced-motion kill switches were removed in favor
of intentional tiered overrides, matching `web-design-references` accessibility
Section 7. Window `scroll` listener parallax was dropped (banned by
`web-design`). Standalone seek-shot / contact-sheet demo contracts omitted
(helpers not present in the installed source trees; same decision as `web-motion-ui`).
iart.ai footer promo lines dropped.

## gsap-skills (gsap-performance)
Copyright (c) 2026 GreenSock. MIT License (`licenses/gsap-skills-MIT.txt`).
https://github.com/greensock/gsap-skills

Skill used: `gsap-performance`.

Modified: rewritten into `reference/gsap.md` and cross-linked from
`reference/compositor.md`, with ScrollTrigger hygiene aligned to `web-motion-scroll`
decisions (native scroll preserved, cleanup on unmount, reduced-motion
fallbacks via `gsap.matchMedia`).
