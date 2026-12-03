# Merge log: web-motion-scroll (`web-motion-scroll`, scroll-driven pages and timelines)

How this skill was built. Status: **released 2026-12-03.**

## Sources (ranked top 5 of `web-motion-scroll`)

| Rank | Source | Location | Size (lines) | License |
|---|---|---|---|---|
| 1 | gsap-scrolltrigger + gsap-timeline + gsap-core | installed skills (greensock/gsap-skills) | 296 + 107 + 254 = 657 | MIT |
| 2 | scroll-craft | nateherkai/scroll-craft (plugin `nateherk-design` 0.3.1) | SKILL 460 + refs ~3.2k + engine ~1.7k + scripts ~1.5k | MIT |
| 3 | gsap-web | `gsap-web` (iart-ai/web-animation-skills) | 225 + 181 + 255 + examples 126 ≈ 787 | MIT (sibling `web-animation-skills-MIT.txt`) |
| 4 | gsap-plugins + gsap-utils | installed skills (greensock/gsap-skills) | 433 + 284 = 717 | MIT |
| 5 | locomotive-scroll | `locomotive-scroll` (freshtechbro/claudedesignskills) | 480 + 503 + 613 + scripts 891 ≈ 2.5k | MIT (sibling `claudedesignskills-MIT.txt`) |

Not merged (rank 6): `scroll-reveal-libraries` (explicitly excluded by brief).

Also excluded by category notes: `gsap-performance` → `web-motion-performance`; do not recreate `gsap-react` / `gsap-frameworks`.

## Structure decision

Split by **job**, not by source (same pattern as `web-design` to `web-motion-ui`):

| File | Job |
|---|---|
| `core.md` | Tweens, timelines, matchMedia / reduced motion |
| `scrolltrigger.md` | Pin, scrub, horizontal, batch, cookbook, cleanup |
| `plugins-utils.md` | Scroll-relevant plugins + `gsap.utils` |
| `smooth-scroll.md` | Native-first; Lenis / Locomotive / ScrollSmoother sync |
| `craft.md` | Brief, journey, grammars, feel, fingerprint, production steps |
| `devices.md` | Act device kit |
| `worldflight.md` | Continuous-world mode |
| `hero-depth.md` | Layered hero compositing |
| `taste.md` | Scroll-page taste floor (fonts merged to web-design) |
| `worlds.md` | Photographic world preambles |
| `assets.md` | Encode pipeline + **paid kie opt-in** |
| `verify.md` | Harness and visual acceptance |

Shipped binaries/helpers: `engine/` (unchanged scrollcraft), `scripts/` (doctor, shoot, encode, workspace, worldflight-assert, **kie labeled**), `templates/`, `examples/` (easing-sanitized).

## Where each source went

| Source content | Destination |
|---|---|
| gsap-core | `core.md` |
| gsap-timeline | `core.md` |
| gsap-scrolltrigger | `scrolltrigger.md` |
| gsap-web SKILL + cookbook | `scrolltrigger.md`, `core.md` (timeline tips), `examples/` |
| gsap-web lenis reference | `smooth-scroll.md` |
| gsap-plugins | `plugins-utils.md` (scroll-relevant; full plugin tables kept lean) |
| gsap-utils | `plugins-utils.md` |
| scroll-craft SKILL + feel/uniqueness/approved | `craft.md` |
| scroll-craft devices / worldflight / hero / taste / worlds / assets / verify | matching `reference/*` |
| scroll-craft engine + scripts + template | `engine/`, `scripts/`, `templates/` |
| locomotive SKILL + gsap_integration + api | `smooth-scroll.md` (curated) |
| locomotive python helpers + starter pack | Dropped (see Dropped) |
| scroll-reveal-libraries | Not merged |

## Conflicts and resolutions

| # | Conflict | Sources | Resolution | Why |
|---|---|---|---|---|
| S1 | Pin `start` values vary | GSAP examples `"top center"` vs web-design pin `"top top"` | Pinned sections always `start: "top top"`. Non-pin triggers may use other starts. | Earlier categories + taste-rules §7. |
| S2 | `window` scroll listeners / scrollY → state | locomotive progress patterns; some tutorials | Banned for animation progress. Use ScrollTrigger, craft engine, or CSS scroll-driven. | web-design Motion / taste-rules. |
| S3 | Smooth scroll as default | locomotive skill; gsap-web Lenis emphasis | **Native first**; Lenis then ScrollSmoother then Locomotive. Reduced-motion skips library. | web-design premium-techniques + a11y. |
| S4 | bounce / elastic / back easings | gsap-core list; gsap-web hero `back.out` | Banned as defaults; examples patched to `power3.out`. Scrub uses `none`. | web-design Motion; `web-motion-ui` I1. |
| S5 | Content hidden until JS (`autoAlpha: 0` sets) | gsap-web batch tips; craft `data-sc-in` | Progressive enhancement / visible-by-default noted; engine hide only with CSS fallback. | web-design reveal rule. |
| S6 | Uniform fade-up tells | cookbook `y: 40` batch; web-design C3 | Allowed as one marketing group or craft device; not every section. | web-design. |
| S7 | Outfit / Inter font suggestions | scroll-craft taste.md | Point to `brand.md` reject list / procedure. | `web-design` C1. |
| S8 | Custom cursors / magnet | craft pointer devices; taste refuse | No custom cursors. Magnet only high MOTION + fine pointer + reduced-motion off. | taste-rules §8; premium-techniques. |
| S9 | gsap-react cleanup | official skills point at useGSAP | Framework-agnostic `gsap.context()` only; note React hook if already in project. | Category brief. |
| S10 | gsap-performance content | related skill links | Not merged; `web-motion-performance`. | Category brief. |
| S11 | Clay / cream-brass / AI purple | craft worlds vs web-design bans | Keep craft bans (already aligned); cream-brass trap stays. | Consistent with `web-design`–4. |
| S12 | Continuous worldflight vs "no continuous chain" | craft SKILL vs worldflight.md | Worldflight only when grammar Continuous world / brief demands it. | craft spine rule 3. |
| S13 | kie.ai always-on generation | craft assets | **Paid opt-in only**; labeled in SKILL, assets.md, kie.mjs banner. | User brief. |
| S14 | Locomotive as peer to GSAP | locomotive skill marketing | Document as optional sync target under smooth-scroll, not default stack. | Astro + native preference. |

## Additions not in any source **[added]**

| Addition | Why |
|---|---|
| Precedence override list in SKILL.md | Pattern from web-design-styles / web-motion-ui. |
| Explicit native-scroll preference order | Resolve S3 cleanly. |
| Paid-API banner on `kie.mjs` + assets.md | User requirement. |
| Visible-by-default notes on batch + `data-sc-in` | Enforce S5. |
| Example easing sanitization | Stop shipping back.out samples. |

## Dropped content

| Content | Source | Reason |
|---|---|---|
| gsap-react / useGSAP as required path | gsap-* skills | Do not recreate; portable cleanup kept |
| gsap-performance | gsap-skills | `web-motion-performance` |
| scroll-reveal-libraries | rank 6 | Explicitly out of scope |
| locomotive `generate_config.py`, `integration_helper.py`, `starter_locomotive/` | locomotive-scroll | Heavy helpers for a non-default library; API covered in markdown |
| locomotive + Three.js advanced pattern | gsap_integration.md | `web-3d` owns 3D |
| Related-skills pointers to unmerged skills (barba, scroll-reveal, r3f) | locomotive SKILL | Avoid dual guidance |
| iart.ai promo footer | gsap-web lenis.md | Marketing |
| Seek-shot.sh / contact-sheet.sh from gsap-web repo root | gsap-web SKILL refs | Not present in installed skill folder; craft `shoot.mjs` covers verification |
| scroll-craft CHANGELOG.md | scroll-craft | Skill history, not agent instruction |
| Persona / "elite" fluff | n/a | Not instruction |
| Duplicate easing tables across GSAP skills | many | Single constrained copy in `core.md` |

## Verification

Done:
- Read every listed source file in full (GSAP skills, gsap-web refs/examples, locomotive SKILL + both references + noted scripts, scroll-craft SKILL + all references + engine/scripts headers and kie.mjs).
- Read Section 1 templates and `web-motion-ui` shape; checked web-design pin / no-listener / reduced-motion rules.
- Copied four MIT license texts into `licenses/`.
- Syntax-checked: `node --check` on all `scripts/*.mjs`; `bash -n` on `encode.sh`.
- SKILL.md front matter: name, description (no `: ` sequences inside the description value), license line.
- Grepped for remaining `<skill>` path placeholders in references (cleared).

Not done:
- No browser / Playwright contact-sheet run.
- No live Lenis/Locomotive/ScrollTrigger demo executed.
- No kie.ai network calls (paid; opt-in).
- Did not deep-diff engine JS against every claim in verify.md (engine copied as upstream).

## Open points for review

1. **Disable `scroll-reveal-libraries` on install?** Recommend yes if it still suggests competing reveal stacks; brief said do not merge, not whether to leave installed.
2. **Locomotive depth:** Is curated `smooth-scroll.md` enough, or should api_reference.md ship as `reference/locomotive-api.md`?
3. **Craft engine as default for marketing?** Recommend: use for full scroll-craft builds; use plain GSAP ScrollTrigger for section-level work inside existing sites.
4. **Hook from `web-design` taste-rules §7:** one line pointing agents at `web-motion-scroll` (defer to `web-design` maintenance, same as `web-motion-ui` animate.md hook).
5. **kie.mjs loads API key at import time** (upstream). Option: gate `probe` behind a `--paid` flag so accidental runs fail softer? Noted, not changed beyond banner.

## Review fixes (2026-12-03)

| Finding | Fix |
|---|---|
| scroll-craft `uniqueness.md` (480 lines), `feel.md` (277), `approved-collection.md` (177) were condensed into ~40 lines of `craft.md`, which still said "full constraints lived in source uniqueness.md" (not shipped) | Restored all three unchanged as `reference/uniqueness.md`, `feel.md`, `approved-collection.md` with a one-line precedence header (scanned first: no fonts, cursor, scroll-listener or dash conflicts). `craft.md` and SKILL.md map now point to them. |
| `scripts/kie.mjs` was edited beyond the banner: model notes (seedream, kling, `--tail` frame-chaining) were deleted (rule: copy scripts unchanged) | Restored the upstream file byte-for-byte plus only the paid opt-in banner; `node --check` passes |
| Engine and other scripts | Verified byte-identical to upstream; all `node --check` / `bash -n` pass |

## Open points: resolved

1. `scroll-reveal-libraries`: turned off on install (rank 6 of this category; reveals are covered here and in `web-motion-ui`).
2. Locomotive: curated `smooth-scroll.md` is enough (Lenis is the preferred library; Locomotive v5 is built on Lenis).
3. Craft engine: agree. Full scroll-craft builds only; plain ScrollTrigger for sections in existing sites.
4. Hook from `taste-rules.md` Section 7: `web-design` follow-up.
5. `kie.mjs`: banner is enough; the key must be set deliberately, and `assets.md` labels it paid.

## Follow-up status (2026-12-03)

The `web-design` follow-ups raised here were applied; see `web-design/MERGE-LOG.md` "Follow-up edits".
