# Merge log: web-design-references (`web-design-references`, themes, colors and reference designs)

How this skill was built. Status: **released 2026-12-03.**

## Sources (all three ranked skills of `web-design-references`)

| Rank | Source | Location | Size | License |
|---|---|---|---|---|
| 1 | awesome-design | `awesome-design` (VoltAgent/awesome-design-md) | 134 DESIGN.md (81,344 lines) + README | MIT |
| 2 | theme-factory | `theme-factory` (anthropics/skills) | SKILL.md 59 lines, 10 themes × 19 lines, showcase PDF | Apache-2.0 |
| 3 | modern-web-design | `modern-web-design` (freshtechbro/claudedesignskills) | SKILL.md 990; references 3,756; scripts 1,255; assets/README.md 367 | MIT |

## Structure decision

All three are look-up material rather than a process, so they form one **library** skill under `web-design`: `reference/` holds short guidance, `library/` holds the bulk data (design files, themes), `scripts/` holds one checker.

modern-web-design is broader than the category (accessibility, performance, interactions). Decision per part:

| Part | Decision | Why |
|---|---|---|
| Token architecture, fluid scales | `reference/tokens.md` | Fits "themes and colors". |
| Trends reference + SKILL.md principles | `reference/trends.md` as a lexicon with verdicts | Most entries conflict with `web-design` as written; kept as vocabulary. |
| `accessibility_guide.md` | `reference/accessibility.md`, corrected, trimmed to what `web-design` lacks | Real gaps in `web-design` (WCAG level table, live regions, dialog pattern, SR keys); many errors in the source. |
| `performance_checklist.md` | `reference/performance.md`, corrected, trimmed | Same reasoning; animation performance left to `web-motion-performance`. |
| `interaction_patterns.md` (1,055 lines, micro-interaction catalog) | **Not merged here. Carried to `web-motion-ui` (UI motion) as an extra source.** | It's a motion catalog; `web-motion-ui` is where its conflicts with emil-design-eng / animate get resolved. The original stays in `~/.agents/skills-disabled/modern-web-design/` after install. |
| `scripts/design_audit.py` | Kept unchanged | Works (tested); complements `web-design`'s detector on built HTML. |
| `scripts/pattern_generator.py` | **Dropped** | Generates the exact defaults `web-design` bans (see Dropped content). |
| `assets/README.md` | **Dropped** | Describes design-token, component and template files that don't exist in the skill. |

## Where each source went

| Source | Destination |
|---|---|
| awesome-design `design-md/` | `library/design-md/` unchanged |
| awesome-design SKILL.md (session-written) + README guidance | `reference/reference-designs.md`; new generated `library/INDEX.md` |
| theme-factory themes + PDF | `library/themes/` unchanged |
| theme-factory SKILL.md | `reference/themes.md` |
| modern-web-design (see table above) | `reference/tokens.md`, `trends.md`, `accessibility.md`, `performance.md`, `scripts/design_audit.py` |

## Conflicts with web-design and corrections

### Reference designs
| # | Issue | Resolution |
|---|---|---|
| L1 | Upstream README says "copy a DESIGN.md, tell your agent build me a page that looks like this" | Principles only, never another brand's identity (trade dress, misleading visitors). Allowed for the brand's own site. |
| L2 | Files list proprietary or reject-listed fonts | Fonts don't carry over; `brand.md` procedure. |
| L3 | 10 files have no `description`; one misspells its brand ("Stripi") | Noted; index falls back to first paragraph. |

### Themes
| # | Issue | Resolution |
|---|---|---|
| T1 | Theme chosen from a "Best used for" category | For websites that is the first-order category reflex; presets are a user-picked starting point that still goes through `web-design`. Unchanged for decks/docs. |
| T2 | No contrast checks | Measured every pair; table of body-safe and large-only pairs. Failures: Modern Minimalist slate on white 4.1, Botanical fern on cream 4.4, Ocean teal on navy 3.9 / on cream 3.8, others. |
| T3 | Fonts are DejaVu / FreeSans system fonts | Fine for server-rendered documents; not web font choices. |
| T4 | Cream backgrounds, purple family, neon cyan, terracotta | Listed as web caveats per theme. |
| T5 | Sunset Boulevard calls `#264653` "Deep Purple" | It's a dark teal; noted. |

### Tokens (modern-web-design)
| # | Issue | Resolution |
|---|---|---|
| K1 | `--ease-spring: cubic-bezier(0.34, 1.56, 0.64, 1)` (overshoot) | Removed (`web-design`: no bounce or elastic). Expo/quart ease-out added; an in-out curve kept for on-screen A-to-B movement. |
| K2 | Fixed blue primary + coral accent in the template | Removed; colors come from the direction. |
| K3 | "minimum 7:1 for text" | Corrected: AA 4.5:1 / 3:1; 7:1 is AAA. |
| K4 | Pure-black elevation shadows | Tinted to the surface hue. |
| K5 | "Dark mode first" token pattern | Theme from the scene sentence; pattern rewritten neutral. |

### Trends
| # | Issue | Resolution |
|---|---|---|
| R1 | Gradient mesh example is the AI purple (`#667eea` → `#764ba2`), animated via `background-position` | Conditional, brand colors only, transform-animated or static. |
| R2 | Custom cursors, scroll indicator, count-up stats, hover scale 1.05-1.1 | Avoid / conditional per `taste-rules.md`; cursor code noted as an always-running rAF loop. |
| R3 | Font lists (Inter, Space Grotesk, Sora, Fraunces, Outfit) and 8-12rem headlines | Replaced by `brand.md` and the 6rem ceiling. |
| R4 | FID as a Core Web Vital | INP replaced it in March 2024. |
| R5 | "Dark mode as default", "micro-interactions everywhere" | Avoid as defaults. |

### Accessibility (all verified against the source text)
| # | Source said | Correction |
|---|---|---|
| A1 | Title "WCAG AAA compliance" | AA is the baseline; AAA targets where practical. |
| A2 | `#666666` = 7.3:1; `oklch(40% 0 0)` = `#666666` | `#666666` on white is 5.7:1; values must be measured. |
| A3 | WCAG 1.4.12 is AAA and sets author minimums | It is AA and is a user-override robustness test. |
| A4 | Only the AAA 44px target size | Added AA 2.5.8 (24px); `web-design` keeps 44px as its own bar. |
| A5 | `*:focus { outline: none }` | Never remove outlines globally. |
| A6 | Custom focus-trap modal, `aria-hidden` toggling | Native `<dialog>` + `showModal()`; fallback uses `inert`. |
| A7 | `role="alert"` plus `aria-live="assertive"`; `role="banner"` etc. on native landmarks | Redundant ARIA removed. |
| A8 | `longdesc`; `role="presentation"` with `alt=""` | Obsolete / redundant; removed. |
| A9 | `role="menuitem"` arrow-key pattern for dropdowns in general | Site nav uses links + disclosure; menu roles for app menus. |
| A10 | Viewport `maximum-scale=5` | Don't set maximum-scale. |
| A11 | Global reduced-motion kill switch | Tiered approach (`web-motion-performance`); the kill switch breaks spinners and `animationend` logic. |
| A12 | `aria-required` + `<abbr>` asterisk on native required inputs | `required` suffices; visible "required" text. |
| A13 | Accessible-font list (Inter, Roboto, Open Sans, Lora; "Comic Sans surprisingly good") | Dropped; fonts via `brand.md`, Atkinson Hyperlegible noted. |
| A14 | Missing | Added WCAG 2.2 criteria: 1.4.10 reflow, 1.4.11 non-text contrast, 2.4.11 focus not obscured, 2.4.13 focus appearance, 3.3.8 accessible authentication, 4.1.3 status messages. |

### Performance
| # | Source said | Correction |
|---|---|---|
| P1 | FID < 100ms target; `getCLS/getFID/getLCP` from web-vitals | INP; web-vitals v4 `onLCP/onINP/onCLS` (v4 removed the `get*` API and FID). |
| P2 | `img { aspect-ratio: attr(width) / attr(height) }` | Not valid CSS; use `width`/`height` attributes or a literal ratio. |
| P3 | `.hero { height: 100vh }` in critical-CSS example | Dropped (`web-design`: `min-height: 100dvh`). |
| P4 | `setTimeout` yield only | `scheduler.yield()` with fallback. |
| P5 | Hero image `loading="eager"` + preload always | LCP image prioritized with `fetchpriority`; preload only if not discoverable. |
| P6 | Missing | Added TTFB/TBT targets, `content-visibility`, font fallback metric overrides, Speculation Rules note. |

## Dropped content

| Content | Source | Reason |
|---|---|---|
| `pattern_generator.py` (hero, card grid, navigation, form) | modern-web-design | Emits the AI purple gradient `#667eea → #764ba2` (`#667eea` appears 11 times), a `100vh` hero with a "Scroll" indicator, and an identical card grid: four `web-design` bans. Nav and form patterns use the same palette. Rewriting it means writing new code, not merging. |
| `assets/README.md` | modern-web-design | Documents files that don't exist in the skill. |
| SKILL.md "Integration with Other Skills" and "Resources" lists | modern-web-design | Point at skill names that were deleted or merged (babylonjs, react-three-fiber, lottie-animations...). |
| 3D runtime detail (object pooling, LOD code) | performance checklist | `web-3d`; a summary is kept. |
| AI-personalization implementation notes, Web3, spatial computing detail | modern-web-design | Out of scope for this library; one-line verdicts kept. |
| React examples (motion button, count-up stat, staggered grid, cursor) | modern-web-design SKILL.md | Motion implementation belongs to `web-motion-ui` to `web-motion-scroll`; count-up stat and cursor are banned defaults. |

## Verification done

- `library/design-md`: 134 folders copied; index generated for all 134.
- Theme contrast: every pair computed (WCAG relative luminance).
- `design_audit.py`: run on a sample HTML page; reports issues and warnings correctly.
- Every accessibility and performance correction above was checked against the source text (one suspected typo was a display truncation and was not logged).

## Open points: resolved

1. `interaction_patterns.md` goes to **`web-motion-ui`**. The source stays in `modern-web-design/references/` until then; the pointer is kept here and in project memory.
2. Accessibility and performance references **stay in this library**. They're look-up material; `web-design` owns the commands (`audit`, `harden`, `optimize`).
3. `pattern_generator.py` **dropped**, not fixed. It encodes four bans; page structure lives in `web-design`.
4. **4.7 MB is fine.** Almost all of it is the 134 DESIGN.md files; `INDEX.md` plus selective reads keep context cost down. No splitting or remote fetch unless a harness starts indexing whole skill trees into prompts.

## Follow-up (not blocking)

Next time `web-design` (`web-design`) is changed for another reason: add one-line pointers from `reference/audit.md` and `reference/optimize.md` to this library. `optimize.md` still lists FID next to INP (lines 8, 199, 229) and shows an image with `loading="lazy"` (line 41) without the LCP exception; this library's `performance.md` is the stricter version. Not worth reopening `web-design` for this alone.

## Follow-up status (2026-12-03)

The `web-design` follow-ups raised here were applied; see `web-design/MERGE-LOG.md` "Follow-up edits".
