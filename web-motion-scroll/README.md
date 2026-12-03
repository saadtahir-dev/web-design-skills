# web-motion-scroll

Scroll-driven pages: GSAP core and timelines, ScrollTrigger, plugins, optional smooth scroll, and the scroll-craft engine and production flow for cinematic pages.

Works under the `web-design` skill: it sets the design direction and wins any conflict unless this skill's `SKILL.md` lists an explicit override.

## Files

- `reference/`: GSAP (core, scrolltrigger, plugins-utils, smooth-scroll) and scroll-craft (craft, uniqueness, feel, approved-collection, devices, worldflight, hero-depth, taste, worlds, assets, verify)
- `engine/`, `templates/`, `examples/`
- `scripts/`: scroll-craft helpers (Node). `kie.mjs` calls the paid kie.ai API and runs only with your own `KIE_AI_API_KEY`
- `MERGE-LOG.md`: how the sources were combined, every conflict and how it was resolved, what was dropped
- `NOTICE.md`, `licenses/`: credits and upstream licenses

## Install

See the [repository README](../README.md#install). If you also have the original source skills installed, turn them off: two sets of overlapping instructions bring back the conflicts this skill resolves.

## Built from

- gsap-core, gsap-timeline, gsap-scrolltrigger, gsap-plugins, gsap-utils (greensock/gsap-skills)
- gsap-web (iart-ai/web-animation-skills)
- locomotive-scroll (freshtechbro/claudedesignskills)
- scroll-craft (nateherkai/scroll-craft)

See `NOTICE.md` for copyright and license details.
