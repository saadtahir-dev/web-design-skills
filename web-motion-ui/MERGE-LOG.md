# Merge log: web-motion-ui (`web-motion-ui`, interface motion and small interactions)

How this skill was built. Status: **released 2026-12-03.**

## Sources (ranked top 5 of `web-motion-ui`)

| Rank | Source | Location | Size (lines) | License |
|---|---|---|---|---|
| 1 | emil-design-eng | `emil-design-eng` (emilkowalski/skills) | SKILL.md 674 | MIT (repo LICENSE; local lock had none) |
| 2 | animate | `animate` | SKILL.md 199 + RECIPES.md 324 = 523 | MIT |
| 3 | apple-design | `apple-design` | SKILL.md 282 | MIT |
| 4 | micro-interaction | `micro-interaction` (iart-ai/web-animation-skills) | SKILL.md 173 + css-recipes 142 + framer-motion-recipes 187 = 502 | MIT |
| 5 | review-animations + improve-animations | `review-animations`, `improve-animations` | 112+187 + 101+115+73 = 588 | MIT |
| Carry-over | interaction_patterns.md | `modern-web-design/references/` (freshtechbro/claudedesignskills) | 1,055 | MIT |

Folded after user approval (ranked 6–7): `find-animation-opportunities` (132 lines) → `review.md` Part C; `animation-vocabulary` (173 lines) → `reference/vocabulary.md`.

License verification: cloned `https://github.com/emilkowalski/skills` to upstream LICENSE; root `LICENSE` is MIT, Copyright (c) 2026 Emil Kowalski. `micro-interaction` and `interaction_patterns` reuse MIT texts already accepted in `web-design-styles` to `web-design-references` (`web-animation-skills-MIT.txt`, `claudedesignskills-MIT.txt`).

## Structure decision

Split by **job**, not by source (same pattern as `web-design` to `web-design-mockups`):

| File | Job |
|---|---|
| `decision.md` | Gate, purpose, tool, tokens, never-ship (Emil core + animate + STANDARDS/AUDIT values) |
| `recipes.md` | Ready-to-build implementations (RECIPES.md + CSS enter/exit from micro-interaction) |
| `gestures.md` | Fluid gesture / spring physics (apple-design + Emil drag sections) |
| `catalog.md` | Broader pattern catalog (interaction_patterns + Motion/React from micro-interaction) |
| `review.md` | Diff review + codebase audit/plans (review-animations + improve-animations) |

`web-design/reference/animate.md` stays the **command** flow. This skill is the deep reference it can point to; recipes and decision tables are not duplicated into `animate.md` in this draft (follow-up for `web-design` if desired).

## Where each source went

| Source content | Destination |
|---|---|
| emil-design-eng: decision framework, springs, components, clip-path, gestures, perf, a11y, Sonner, stagger, debug, checklist | `decision.md`, `recipes.md`, `gestures.md` |
| animate SKILL.md: build sequence, hard rules, never-ship, output format | `decision.md`, `SKILL.md` how-to |
| animate RECIPES.md | `recipes.md` (primary) |
| apple-design: response, 1:1, interruptibility, springs, velocity, projection, rubber-band, materials, multimodal, reduced motion | `gestures.md` |
| apple-design: typography §15, eight principles §16 | Dropped (duplicates `web-design` brand/product rules) |
| micro-interaction SKILL + css-recipes | `recipes.md` (allow-discrete, @starting-style, interpolate-size), `catalog.md` |
| micro-interaction framer-motion-recipes | `catalog.md` Section 8 |
| review-animations + STANDARDS | `review.md` Part A; values unified in `decision.md` |
| improve-animations + AUDIT + PLAN-TEMPLATE | `review.md` Part B |
| interaction_patterns.md | `catalog.md` (curated) |
| find-animation-opportunities | `review.md` Part C |
| animation-vocabulary | `reference/vocabulary.md` |

## Conflicts and resolutions

| # | Conflict | Sources | Resolution | Why |
|---|---|---|---|---|
| I1 | Bounce/elastic CSS vs `web-design` "no bounce, no elastic" | micro-interaction overshoot bezier `0.34,1.56,0.64,1`; interaction_patterns magnetic `elastic.out`; web-design Motion | Ban bounce/elastic **CSS easings**. Springs may use bounce 0.1–0.3 only for momentum gestures (C15). | web-design wins; C15 already scoped springs. |
| I2 | Emil strong curves vs animate.md quart/quint/expo | emil `--ease-out: 0.23,1,0.32,1` vs web-design `--ease-out-quart` etc. | Adopt Emil's three UI tokens as the interaction set; note they are the same ease-out family. Prefer whichever tokens the project already defines. | Compatible; avoid two parallel token sets. |
| I3 | Exit with ease-in | micro-interaction "exit faster (ease-in)" | Exits stay **ease-out** at ~75% enter duration (`animate.md`). | Emil + web-design forbid ease-in on UI. |
| I4 | Hover scale 1.05–1.1 / whileHover 1.03–1.05 | interaction_patterns, animate.md micro-interactions, micro-interaction | Cap UI hover at **1.03**; marketing media zoom at **1.05**; always fine-pointer gated. | Larger scales are an AI hover tell; Emil review uses 1.05 only as gated example. |
| I5 | Spring overshoot as default | apple-design damping 0.8 examples; Emil bounce 0.2 recipe | Default critically damped (`bounce: 0`). Bounce only after momentum. | Matches apple-design prose and web-design C15. |
| I6 | Reduced-motion global kill switch | micro-interaction / css-recipes `* { 0.01ms !important }`; web-design-references a11y §7 | Tiered: drop travel, keep opacity/color/feedback. No global kill switch. | Already corrected fact in `web-design-references`; `web-motion-performance` owns depth. |
| I7 | `window` scroll listener for progress | interaction_patterns §8.2 | Dropped. Use CSS scroll-driven or `web-motion-scroll` ScrollTrigger. | taste-rules §7 ban. |
| I8 | Uniform scroll fade-up (`y: 50`) | interaction_patterns §8.1; web-design uniform entrance tell | Marketing-only clip-path reveal, once; content visible by default. | web-design C3 / Motion rules. |
| I9 | Custom cursors / magnetic buttons | interaction_patterns magnetic; taste-rules ban custom cursors | Drop magnetic+elastic; no custom cursors. | taste-rules §8. |
| I10 | Ripple as default press | interaction_patterns; animate.md mentions ripple | Optional brand choice; default press is scale 0.97. | Restraint; scale is cheaper and universal. |
| I11 | Accordion `height` animation | Emil recipes tolerate height; web-design "don't animate layout" | Explicit **[merged]** exception for collapse panels only, short duration; prefer grid-rows / interpolate-size. | Practical necessity; documented override. |
| I12 | Glass toolbars from apple-design | apple-design §12 vs glass.md §0 | Glass only on nav/overlays/controls-over-media. | `web-design-styles` rule. |
| I13 | Toast 400ms `ease` vs sub-300ms UI rule | Emil/Sonner personality vs 300ms UI cap | Allowed for toast/marketing personality when cohesive; UI chrome stays under 300ms. | Emil cohesion principle; noted in recipes. |
| I14 | Motion `x`/`y`/`scale` vs micro-interaction recipes using them | Emil perf warning vs iart recipes | Keep warning for busy pages; recipes may use shorthands for simple demos but document the full-`transform` upgrade. | Perf truth from Emil. |
| I15 | apple-design typography / eight principles | apple-design vs web-design brand.md | Dropped from this skill. | Avoid contradicting font procedure and absolute bans. |

## Additions not in any source **[added]**

| Addition | Why |
|---|---|
| Precedence override list in SKILL.md | Same pattern as `web-design-styles`. |
| Hover scale caps (1.03 / 1.05) | Resolve I4 cleanly. |
| Pointer from `review.md` hunt section to ranks 6–7 open point | Keep find-opportunities usable without merging yet. |
| Explicit "content visible by default" on scroll reveal recipe | Enforce web-design reveal rule in the recipe itself. |
| Progress bar via `scaleX` instead of `width` | Fix interaction_patterns layout animation. |

## Dropped content

| Content | Source | Reason |
|---|---|---|
| Initial "I'm ready… animations.dev course" gate | emil-design-eng | Persona / promo; not instruction for merged skill |
| Apple typography §15, eight principles §16 | apple-design | Duplicates web-design; font procedure lives in brand.md |
| Magnetic button + elastic.out | interaction_patterns | Elastic banned; high-frequency noise |
| Vanilla-tilt as default | interaction_patterns | Decorative default; vestibular risk |
| Scroll progress `window` listener | interaction_patterns | Banned pattern |
| Global reduced-motion nuke | micro-interaction | Breaks loaders; a11y §7 |
| Overshoot cubic-bezier on switches/buttons | micro-interaction css-recipes | Bounce CSS banned |
| Exit ease-in guidance | micro-interaction | Conflicts with never ease-in |
| Standalone HTML seek-shot deliverable contract | micro-interaction | Demo harness; scripts already under web-design-styles; not needed for production UI skill |
| iart.ai footer promo line | framer-motion-recipes | Marketing |
| (none for ranks 6–7) | — | Folded after user "do all" |
| Duplicate easing/duration tables | many Emil files | Single copy in `decision.md` |

## Verification

Done:
- Read every listed source file in full (including interaction_patterns.md 1–1055).
- Read Section 1 templates (web-design SKILL, MERGE-LOG C1–C17, taste-rules §7–9, animate.md, glass §0, a11y §7, mockups shape).
- Cloned emilkowalski/skills; confirmed MIT LICENSE.
- Copied three LICENSE files into `licenses/`.
- Checked SKILL.md front matter: name, description (no `: ` sequences inside the description value), license line.
- Grepped draft for `elastic`, `ease-in` misuse, `transition: all` as advice, `window.addEventListener('scroll'` (see below).

Not done:
- No runtime animation demos executed.
- No browser feel-check of recipes.
- Did not edit `web-design/reference/animate.md` to point here (follow-up).

Syntax: no scripts shipped in this skill; nothing to `node --check`.

## Open points: resolved in this revision

1. **Ranks 6–7 folded** into `review.md` Part C and `vocabulary.md`.
2. **Toast 400ms `ease` (I13):** kept as personality carve-out for toast/marketing cohesion.
3. **Ripple (I10):** kept optional in `catalog.md`, not the default press.
4. **`animate.md` hook:** applied later in `web-design` (see its MERGE-LOG "Follow-up edits"). Original suggestion:

   > Deep UI motion reference (recipes, gestures, review): skill `web-motion-ui` when installed.

5. **Install originals:** now eight skills (top 5 + ranks 6–7). See README.

## Review fixes (2026-12-03)

| Finding | Fix |
|---|---|
| Verification listed "Did not fold ranks 6–7" while the open points say they were folded | Stale line removed |
| Toast `400ms ease` carve-out (I13) not in SKILL.md's override list (prompt rule 6) | Added to SKILL.md Precedence |
| `--ease-out` defined with a different value than `web-design-references` `tokens.md` | Note in `decision.md`: keep the project's existing token; don't redefine |
| License | Verified: emilkowalski/skills LICENSE (MIT) matches the copied file |

Approved for install. Follow-up for `web-design`: one-line pointer from `web-design/reference/animate.md` to this skill.

## Follow-up status (2026-12-03)

The `web-design` follow-ups raised here were applied; see `web-design/MERGE-LOG.md` "Follow-up edits".
