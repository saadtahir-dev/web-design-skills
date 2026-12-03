# Merge log: web-motion-libraries (`web-motion-libraries`)

How this skill was built. Status: **released 2026-12-03.**

## Sources

| Rank | Source | Location | Size (approx lines) | License |
|---|---|---|---|---|
| 1 | svg-animation | `svg-animation` | 381 | MIT (web-animation-skills) |
| 2 | page-transition-animation | `page-transition-animation` | 394 | MIT (web-animation-skills) |
| 3 | motion-framer | `motion-framer` | SKILL 932 + api_reference 1077 (+ assets) | MIT (claudedesignskills) |
| 4 | lottie-animation | `lottie-animation` | 413 | MIT (web-animation-skills) |
| 5a | animejs | `animejs` | SKILL 525 + refs ~1804 | MIT (claudedesignskills) |
| 5b | react-spring-physics | `react-spring-physics` | SKILL 464 + refs ~1869 | MIT (claudedesignskills) |
| 5c | rive-interactive | `rive-interactive` | SKILL 586 + api 333 | MIT (claudedesignskills) |
| 5d | barba-js | `barba-js` | SKILL 871 + refs ~3889 | MIT (claudedesignskills) |
| 5e | animated-component-libraries | `animated-component-libraries` | SKILL 824 + refs ~1708 | MIT (claudedesignskills) |
| + | ascii-animation | `ascii-animation` | 373 + script | MIT (web-animation-skills) |

Not merged / not recreated: `lottie-animations` (freshtechbro duplicate, out of scope for this collection).

## Structure decision

Split by **job**, not by source repo:

| Destination | Jobs |
|---|---|
| `choose.md` | Picker, React-only flags, engine mixing |
| `svg.md` | SVG techniques |
| `page-transitions.md` | View Transitions + Barba + Motion/Next |
| `lottie.md` / `rive.md` | Designer-runtime playback |
| `animejs.md` / `motion.md` / `springs.md` | Code-first engines |
| `components.md` | Magic UI / React Bits |
| `ascii.md` | ASCII |

Deep API dump references (Barba hooks guide, Zdog-sized Motion API, Magic UI catalogs) were condensed into working patterns. Full catalogs duplicate upstream docs and inflate the skill without changing agent behavior.

## Where each source went

| Source | Destination |
|---|---|
| svg-animation SKILL + svg-techniques | `reference/svg.md` |
| page-transition-animation SKILL + full-examples | `reference/page-transitions.md` (VT + Motion/Next) |
| barba-js SKILL (+ condensed hooks/patterns) | `reference/page-transitions.md` §3 |
| lottie-animation SKILL + integration-and-export | `reference/lottie.md` |
| rive-interactive SKILL + api_reference | `reference/rive.md` |
| animejs SKILL (+ condensed stagger/timeline) | `reference/animejs.md` |
| motion-framer SKILL (+ condensed API) | `reference/motion.md` |
| react-spring-physics SKILL + physics_guide (tuning) | `reference/springs.md` |
| animated-component-libraries SKILL | `reference/components.md` |
| ascii-animation SKILL + rendering + script | `reference/ascii.md`, `scripts/img-to-ascii.mjs` |
| All | `reference/choose.md`, `SKILL.md` |

## Conflicts and resolutions

| # | Conflict | Sources | Resolution | Why |
|---|---|---|---|---|
| L1 | Page transitions: Framer/Barba-first vs View Transitions | page-transition, barba vs brief + Astro | **View Transitions default**; Barba MPA fallback; Motion FrozenRouter React fallback | Brief + Astro native support |
| L2 | Bounce/elastic / wobbly springs | motion-framer, react-spring, anime spring | Critically damped default; visible bounce only for gesture momentum | `web-design` + `web-motion-ui` C15 |
| L3 | Hover scale 1.1 / 1.2 | motion-framer, components | Cap ≤ 1.03 UI / ≤ 1.05 media | `web-motion-ui` |
| L4 | `window` scroll listeners | svg-techniques, lottie, animejs | Banned; IO / ScrollTrigger / whileInView | `taste-rules` §7 |
| L5 | Mix GSAP + Motion on same node | motion-framer "With GSAP" | One engine per element tree; wrapper-only OK | `taste-rules` §7 |
| L6 | easeInOut / power2.inOut as default | many sources | Prefer out-expo / power3.out for UI | `web-design` Motion |
| L7 | Marquee / KPI / particles defaults | animated-component-libraries | Gate via `web-design` bans | Parent skill wins |
| L8 | R3F / babylon integration notes | motion, springs, rive related | Drop; do not recreate stacks out of scope for this collection | `web-3d` brief |
| L9 | Uniform stagger entrances | anime, motion, components | One list/group only | AI tell |
| L10 | `100vh` containers | barba | Use `100dvh` | `web-design` |
| L11 | ascii unranked | ascii-animation | **Include** (user brief) | Explicit request |
| L12 | lottie-animations duplicate | (deleted) | Do not recreate | Brief |

## Additions **[added]**

- React-only table in `choose.md`.
- Explicit View Transitions / Astro-first page-transition policy.
- anime.js v3 vs v4 API note.
- Rive package name drift note (`rive-react` vs `@rive-app/*`).
- Single-Lottie-skill note (no `lottie-animations` revival).

## Dropped content

| Content | From | Why |
|---|---|---|
| Persona / marketing footers ("Built by iart.ai…") | iart skills | Not instruction |
| Full Motion / Barba / Magic UI / anime API encyclopedias | references/* | Condensed; upstream docs remain source of truth |
| Python codegen CLIs (`*_generator.py`, etc.) | freshtechbro scripts | Boilerplate generators; not required for correctness |
| Vite/React starter asset trees | motion-framer, etc. | Large; not needed in skill pack |
| Seek-shot / contact-sheet helpers | referenced by iart but not installed locally | Missing from installs; not cloned |
| R3F / babylon / playcanvas pointers | several | Deleted stacks |
| Duplicate lottie skill content | lottie-animations | Deleted on purpose |
| Infinite loop / shake as defaults | motion form shake, etc. | Keep pattern only with a11y care; no perpetual loops on content |

## Verification

- Licenses: MIT copies from sibling `web-motion-ui/licenses/` (same upstream texts).
- `node --check scripts/img-to-ascii.mjs` (syntax OK).
- SKILL.md front matter: name / description / license; description has no `: ` sequences; description length ~419 chars.
- Sources: every SKILL.md read in full; every iart reference read in full; freshtechbro deep API refs (Motion api_reference, anime refs, react-spring refs, Barba refs ~3.8k, Magic UI catalogs) read in substantial parts and condensed (exhaustive prop tables not copied verbatim).
- Not run: browser demos, npm installs, MorphSVG free-status live check, Rive package resolve, anime v4 migration, Astro View Transitions smoke.

## Open points for review

1. Confirm ascii-animation stays.
2. Confirm Barba kept as secondary (not dropped entirely).
3. Whether to add a one-line pointer from `web-design/reference/animate.md` to this skill after install.
4. Rive: standardize install on `@rive-app/react-canvas` vs keep source's `rive-react`.
5. anime.js: document v4 `animate` API in a follow-up if projects standardize on v4.
6. Depth: expand Barba hooks or Magic UI catalog if condensation is too aggressive.

## Review fixes and resolved open points (2026-12-03)

| Finding | Fix |
|---|---|
| Dropped-content row says seek-shot / contact-sheet helpers were "not installed; not cloned" | They ship in `web-design-styles/scripts/`; SKILL.md now points there |
| API encyclopedias condensed | Accepted (they drift); SKILL.md adds "check installed version, fetch current docs" |
| Rive install showed deprecated `rive-react` first | Standardized on `@rive-app/react-canvas` (same hooks) |

1. ascii-animation stays. 2. Barba stays as the MPA fallback after View Transitions. 3. `animate.md` pointer: `web-design` follow-up. 4. Rive: `@rive-app/react-canvas`. 5. anime.js: v3 examples stay, flagged; check the installed major version. 6. Depth: expand later only if agents miss APIs.
