# Merge log: web-motion-performance (`web-motion-performance`, motion performance and accessibility)

How this skill was built. Status: **released 2026-12-03.**

## Sources (ranked `web-motion-performance`)

| Rank | Source | Location | Size (lines) | License |
|---|---|---|---|---|
| 1 | accessible-animation | `accessible-animation` (iart-ai/web-animation-skills) | SKILL.md 231 + patterns.md 196 = 427 | MIT (`web-animation-skills-MIT.txt`) |
| 2 | gsap-performance | `gsap-performance` (greensock/gsap-skills) | SKILL.md 79 | MIT |
| 3 | 60fps-animation | `60fps-animation` (iart-ai/web-animation-skills) | SKILL.md 210 + patterns-and-profiling.md 132 = 342 | MIT |

Empty READMEs in accessible-animation and 60fps-animation: nothing to merge.

License verification: reused `web-animation-skills-MIT.txt` already accepted in Categories 2/5; copied GreenSock MIT from upstream LICENSE into `licenses/gsap-skills-MIT.txt`.

## Structure decision

Split by **job**, not by source (same pattern as `web-design` to `web-motion-ui` / `web-motion-ui`):

| File | Job |
|---|---|
| `reduced-motion.md` | Tier model, CSS/JS gating, library patterns, WCAG (accessible-animation primary) |
| `compositor.md` | Property costs, FLIP, height, thrashing, will-change (60fps primary) |
| `gsap.md` | GSAP-specific perf (gsap-performance) |
| `audit.md` | Classification checklist + DevTools profiling + verify |

`web-design-references` accessibility Section 7 and performance.md stay the site-level pointers; this skill is the deep animation target they reference.

## Where each source went

| Source content | Destination |
|---|---|
| accessible-animation: three tiers, CSS/JS gating, GSAP matchMedia, Lenis, React hook, Framer, WCAG, marquee pause, gotchas | `reduced-motion.md` |
| accessible-animation patterns.md: controller, matchMedia teardown, MotionConfig, Lenis live toggle, marquee, audit checklist, testing | `reduced-motion.md`, `audit.md` |
| accessible-animation global `0.01ms` `*` net | Dropped (see P1) |
| accessible-animation seek-shot / contact-sheet / Playwright demo contract | Dropped (see Dropped) |
| 60fps-animation: transform/opacity rule, shadow pseudo, FLIP, height auto, thrashing, will-change, property sheet | `compositor.md` |
| 60fps patterns: accordion, FLIP reorder, JIT will-change, profiling walkthrough | `compositor.md`, `audit.md` |
| 60fps global `0.001ms` `*` net | Dropped (P1) |
| 60fps window scroll parallax rAF loop | Dropped (P2) |
| 60fps seek-shot deliverable | Dropped |
| gsap-performance: transform preference, will-change, batching, stagger, quickTo, ScrollTrigger, cleanup | `gsap.md` (+ cross-links in `compositor.md`) |

## Conflicts and resolutions

| # | Conflict | Sources | Resolution | Why |
|---|---|---|---|---|
| P1 | Global reduced-motion kill switch vs tiered approach | accessible-animation + 60fps `* { 0.01ms/0.001ms !important }`; web-design-references a11y §7; web-motion-ui I6 | **Ban the global nuke.** Ship intentional Tier 1/2/3 overrides only. Optional note: `0.01ms` on a *single* waiter element if needed. | User brief + `web-design-references` corrected fact; loaders/`animationend` break under `*`. |
| P2 | `window` scroll + `scrollY` parallax | 60fps patterns-and-profiling; taste-rules §7 ban | Dropped. Point to CSS scroll-driven / IntersectionObserver / GSAP ScrollTrigger (`web-motion-scroll`). | Already decided in `web-design`/5. |
| P3 | Accordion `transition: none` under reduce vs Tier 3 "keep meaning" | 60fps accordion snippet | Instant open/close under reduce is correct for height travel (Tier 2). Keep grid/`interpolate-size` when motion allowed (`web-motion-ui` I11 carve-out). | Height travel is vestibular-adjacent; meaning is the open state, not the slide. |
| P4 | `filter` / blur animate freely vs "expensive, avoid" | taste-rules 7.A allows premium materials; 60fps says avoid | Prefer opacity cross-fade; allow blur/clip-path/mask when they stay smooth; never animate huge blur radii by default. | Listed **[merged]** override in SKILL.md. |
| P5 | Ease tokens / `cubic-bezier(0.2,0,0,1)` in FLIP samples | 60fps samples vs web-design expo family / Emil UI tokens | Keep samples on ease-out family; map to project `--ease-out` where present. No bounce/elastic. | C15 / `web-motion-ui` I2. |
| P6 | `ease: "none"` on scrub parallax | accessible-animation GSAP sample vs "no linear for UI" | Allowed for scroll-scrubbed progress only; UI transitions stay ease-out. | Same distinction as `web-motion-scroll` scrub. |
| P7 | Framer / React guidance in Astro-first sites | accessible-animation Framer sections; `web-motion-scroll` deleted gsap-react | Keep as "when stack is React" notes; CSS + matchMedia + GSAP remain default path. | Don't recreate deleted React-GSAP skills; don't strip useful React a11y. |
| P8 | Seek-shot scripts referenced but missing | both iart skills mention `scripts/seek-shot.sh` | Omit packaged demo contract (not in installed trees). Audit verify uses DevTools + OS/emulation. | Same as `web-motion-ui` micro-interaction cut. |
| P9 | `mousemove` vs `pointermove` in quickTo sample | gsap-performance uses mousemove | Prefer `pointermove` in merged sample; gate behind reduced-motion + fine pointer. | Modern input; a11y consistency. |

## Additions not in any source **[added]**

| Addition | Why |
|---|---|
| Explicit ban + rationale for global `*` nuke in `reduced-motion.md` §2 | Deliver `web-design-references` / user requirement as first-class rule, not a footnote |
| Single-element `0.01ms` exception for `animationend` waiters | Preserve the useful gotcha without the global anti-pattern |
| Scroll-driver ban section in `compositor.md` §8 | Close the hole left by dropping 60fps parallax sample |
| Findings table template in `audit.md` | Make tier audits reviewable like `web-motion-ui` review.md |
| Precedence override list in SKILL.md | Same pattern as `web-design-styles` / `web-motion-ui` |

## Dropped content

| Content | Source | Reason |
|---|---|---|
| Global `* { animation-duration: 0.01ms !important }` safety net | accessible-animation | Contradicts a11y §7; breaks Tier 3 |
| Global `* { … 0.001ms … }` gate | 60fps patterns | Same |
| `window` scroll listener parallax rAF | 60fps patterns | taste-rules §7 ban |
| Seek-shot / contact-sheet / standalone HTML output contract | both iart skills | Scripts absent; demo harness not needed for production skill |
| iart.ai footer promo lines | both reference footers | Marketing |
| Empty README.md files | both iart skills | Nothing to keep |
| Duplicate will-change / transform advice across three sources | all | Single copy in `compositor.md` + GSAP delta in `gsap.md` |

## Verification

Done:

- Read every listed source file in full (accessible-animation SKILL + patterns; gsap-performance SKILL; 60fps SKILL + patterns-and-profiling).
- Read `web-design-references` accessibility §7 and performance.md; `web-motion-ui` decision §7 / I6; taste-rules §7 / 7.A; CURSOR-MERGE-PROMPT `web-motion-performance` notes.
- Copied two LICENSE files into `licenses/`.
- Checked SKILL.md front matter: name, description (no `: ` sequences inside the description value), license line.
- Grepped draft for banned patterns (below).

Not done:

- No runtime animation demos or DevTools profiling executed.
- No browser feel-check of FLIP / grid accordion / GSAP samples.
- Did not edit `web-design-references/reference/accessibility.md` to link the new path by name (it already says "`web-motion-performance`"; optional follow-up).
- Did not install or disable originals.

Syntax: no scripts shipped; nothing to `node --check`.

### Grep self-check (draft)

- No advised global `animation-duration: 0.01ms !important` on `*` (only shown as **BANNED** example).
- No `window.addEventListener('scroll'` in shipped guidance.
- No bounce/elastic CSS easings recommended.
- Tiered reduce examples keep opacity/color/loaders.

## Open points for review

1. **Point accessibility.md §7 at this folder by name?** Currently says "`web-motion-performance`". Recommend one-line update to ` `web-motion-performance` ` after install.
2. **Framer / React sections:** keep as conditional notes (current), or move to `web-motion-libraries` `motion-framer` and leave only CSS/GSAP here?
3. **`interpolate-size` support claim:** sourced as Chrome 129+; not re-verified against MDN in this run. OK as progressive enhancement beside grid fallback?
4. **Lenis guidance:** keep destroy/recreate pattern, or say "prefer never ship Lenis" given native-scroll preference in `web-motion-scroll`?

## Review notes and resolved open points (2026-12-03)

- Code spot-checked: matchMedia controller, `gsap.matchMedia()` tiers, Lenis create/destroy. Sound.
- Note (not changed): the GSAP sample uses `gsap.from(".card", { opacity: 0, scrollTrigger })`, which hides cards until their trigger fires. Acceptable GSAP practice, but `web-design` prefers content visible by default; prefer `gsap.fromTo` with `immediateRender: false` or animate only transform where screenshots/headless renders matter.

1. Name this skill in `web-design-references` `accessibility.md` Section 7: yes, done at install.
2. Framer / React notes: keep as conditional notes here; API depth lives in `web-motion-libraries` `motion.md`.
3. `interpolate-size`: Chromium 129+ is correct; keep as progressive enhancement beside the grid-rows fallback.
4. Lenis: keep the destroy/recreate pattern (Lenis is opt-in per `web-motion-scroll`).
