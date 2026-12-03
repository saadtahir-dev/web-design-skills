# Notice

`web-motion-scroll` is a merged skill. It combines and modifies the following works.

## gsap-skills (gsap-core, gsap-timeline, gsap-scrolltrigger, gsap-plugins, gsap-utils)
Copyright (c) 2026 GreenSock. MIT License (`licenses/gsap-skills-MIT.txt`).
https://github.com/greensock/gsap-skills

Modified: rewritten into `reference/core.md`, `reference/scrolltrigger.md`, and
`reference/plugins-utils.md`, with bounce/elastic easings constrained, pin start
pinned to `"top top"`, and React-specific skill recreation omitted as described
in `MERGE-LOG.md`. `gsap-performance` was not merged (`web-motion-performance`).

## scroll-craft (nateherkai / nateherk-design)
Copyright (c) 2026 Nate Herk. MIT License (`licenses/scroll-craft-MIT.txt`).
https://github.com/nateherkai/scroll-craft

Skills used: skill body, `references/*`, `engine/`, `scripts/`, templates.

Modified: creative/production flow condensed into `reference/craft.md`; device,
taste, worlds, worldflight, hero-depth, assets, and verify references adapted
for `web-design` precedence (fonts, no custom cursors, native-scroll default,
visible-by-default). `scripts/kie.mjs` labeled **paid API opt-in only**. Engine
copied unchanged aside from living under this skill's `engine/` path.

## web-animation-skills (gsap-web)
Copyright (c) 2026 iart.ai. MIT License (`licenses/web-animation-skills-MIT.txt`).
https://github.com/iart-ai/web-animation-skills

Modified: ScrollTrigger cookbook and Lenis sync merged into
`reference/scrolltrigger.md` and `reference/smooth-scroll.md`; standalone
examples adapted (back/elastic easings removed). Promo footer text dropped.
Seek-shot helper scripts from the upstream repo root were not present in the
installed skill folder and were not cloned for this draft.

## claudedesignskills (locomotive-scroll)
Copyright (c) 2025 Claude Skills Project. MIT License (`licenses/claudedesignskills-MIT.txt`).
https://github.com/freshtechbro/claudedesignskills

Modified: Locomotive patterns and GSAP proxy wiring curated into
`reference/smooth-scroll.md` as an opt-in after native scroll / Lenis. Python
config helpers and the `starter_locomotive` asset pack were not copied (API
coverage is in the markdown; prefer Lenis when smooth scroll is earned).
Three.js sync example and references to unmerged skills were dropped.
