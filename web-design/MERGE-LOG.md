# Merge log: web-design (`web-design`, design process and direction)

How this skill was built. Records what each source contributed, every conflict between sources, how it was resolved, and what was dropped. Status: **released 2026-12-03.**

## Sources (ranked top 5 of `web-design`)

| Rank | Source | Version / location | Size | License |
|---|---|---|---|---|
| 1 | Impeccable | plugin `impeccable` 3.5.0 (pbakaus/impeccable) | SKILL.md 175 lines, 27 references (6,545 lines), 60 scripts | Apache-2.0 |
| 2 | design-taste-frontend | `design-taste-frontend` (Leonxlnx/taste-skill `skills/taste-skill`) | 1,207 lines | MIT |
| 3 | frontend-design | plugin `frontend-design@claude-plugins-official` 1.1.1 | 71 lines | Apache-2.0 |
| 4 | redesign-existing-projects | `redesign-existing-projects` (taste-skill `skills/redesign-skill`) | 178 lines | MIT |
| 5 | high-end-visual-design | `high-end-visual-design` (taste-skill `skills/soft-skill`) | 98 lines | MIT |


## Structure decision

Impeccable is the base because it is the most complete (command system, register split, scripts, detector). Its `reference/` and `scripts/` are copied with only mechanical changes. The other four sources were rewritten into four new reference files and into SKILL.md. Layout follows the `_SKILLS/iphone-duo-optimization` pattern: a coordinating SKILL.md with a reference map, detail in `reference/`, helpers in `scripts/`.

## Where each source went

| Source content | Destination |
|---|---|
| Impeccable SKILL.md (setup, general rules, copy, bans, slop test, commands, routing) | SKILL.md (kept nearly whole, edited for merges below) |
| Impeccable `reference/*.md` (27 files) | `reference/` unchanged except path and name edits |
| Impeccable helper agents (asset producer, manual-edit applier) | `agents/` (names unchanged): Codex TOML + `openai.yaml` at top level, `claude/` and `cross-harness/` Markdown |
| Impeccable `scripts/` | `scripts/` minus `pin.mjs`, `cleanup-deprecated.mjs`; `context.mjs` update check disabled |
| frontend-design: subject grounding, plan-review-build, restraint, writing, calibration list | SKILL.md: Design process, Typography, Layout, Motion, Copy, Calibration |
| taste: brief inference, dials, layout discipline, states, content, motion rules, AI tells, pre-flight | `reference/taste-rules.md` |
| taste: design-system map, stack, icons, appendices A-C | `reference/design-systems.md` |
| taste Section 11 + redesign-existing-projects (audit, techniques, fix priority, rules) | `reference/redesign.md`; upgrade techniques to `premium-techniques.md` |
| taste Section 10 vocabulary + high-end-visual-design | `reference/premium-techniques.md` |

## Conflicts and resolutions

| # | Topic | Sources in conflict | Resolution | Why |
|---|---|---|---|---|
| C1 | Font recommendations | redesign + taste suggest Outfit, Plus Jakarta Sans (high-end), Inter Tight; Impeccable brand.md reject-lists Outfit, Plus Jakarta Sans, Inter, IBM Plex, Space Grotesk... | Impeccable's font procedure and reject list win. Specific font suggestions from taste sources removed. | Suggested fonts are on the reject list; keeping both makes the skill contradict itself. |
| C2 | Eyebrows | high-end mandates a pill eyebrow above every H1/H2; Impeccable bans repeated eyebrows; taste caps at 1 per 3 sections; frontend-design calls them a tell | Max 1 per 3 sections (taste's mechanical rule), stated as an absolute ban in SKILL.md. | 4 of 5 sources agree; taste gives a checkable number. |
| C3 | Entrance motion | high-end: every element fades up with blur over 800ms+; frontend-design: per-section fade-ups read as AI; Impeccable: no uniform reflex, but never ship zero motion | Impeccable + frontend-design rule: one orchestrated moment, reveals fit their content, content visible by default. High-end's curve kept as an option. | Majority view; the high-end rule is the exact tell the others ban. |
| C4 | Glass nav | high-end mandates a floating glass pill nav; Impeccable bans glass as default | Glass allowed on navigation-layer elements only, as an option (premium-techniques 2.C). | Matches Impeccable and this collection's Liquid Glass rule (navigation layer only, never content). |
| C5 | Double bezel | high-end mandates it on all cards and containers; Impeccable: cards are lazy, nested cards always wrong | Option for one deliberate frame (hero media, featured card), not a card system. | Mandatory use contradicts the nested-card ban. |
| C6 | Pure black | taste + redesign: never `#000`, use `#0a0a0a`/`#111`; frontend-design: tinted near-black (`#0B0B0B`, `#111`) standing in for black is a tell | Neither is a default; choose the darkest value for the brand on purpose (SKILL.md Color). | The two sources call each other's answer the default. Making it a decision satisfies both. |
| C7 | Light / dark mode | taste: dual mode mandatory for consumer pages; Impeccable: theme decided by a scene sentence | Scene sentence decides; both themes only when the brief needs both, then design and test both. | Impeccable's rule is the more deliberate one; dual mode by mandate doubles work and is itself a default. |
| C8 | Stack defaults | taste: React/Next + Tailwind v4 + Motion; Impeccable: use the existing framework, Astro for brand greenfield | Existing project stack wins; greenfield asks, defaulting to Astro for brand. taste's React rules kept for when React is the stack. | Never migrate a project's stack (redesign rules agree). |
| C9 | Icons | taste: Phosphor/Hugeicons/Radix/Tabler, Lucide discouraged; high-end: ultra-light only; Impeccable: use the project's set | Project's existing set wins; taste's order for greenfield; light strokes preferred for premium. | Same principle as C8. |
| C10 | Image sourcing | taste + redesign: picsum seeds; Impeccable: verified Unsplash URLs, never guessed | Verified real images; picsum only in prototypes, never shipped. | Picsum images are random and unrelated to the brand. |
| C11 | Em dash | taste: banned everywhere incl. en dash; Impeccable: banned in copy (and `--`); frontend-design: lists `WORD — fragment` labels as a tell | Banned as separators in user-facing copy (em, en, `--`); ranges use hyphen. | Union of the rules, scoped to user-facing text. |
| C12 | Serif | taste: serif very discouraged as default; frontend-design + Impeccable: choose by brand voice | Serif needs a stated brand reason; sans also goes through the brand.md procedure. | Keeps taste's warning without making sans a reflex. |
| C13 | Accent count | redesign: one accent only; Impeccable: four color strategies including Full palette | One accent under Restrained; other strategies follow colorize.md. | Impeccable's strategy model is a superset. |
| C14 | Texture / grain | redesign: add noise to flat sections; Impeccable / frontend-design: cut decoration that doesn't serve the brief | Texture is an option when it fits the brand; perf rule (fixed overlay only) kept. | Mandated texture is decoration by default. |
| C15 | Motion curves | high-end: custom cubic-bezier, spring physics everywhere; Impeccable: exponential ease-out, no bounce/elastic | Exponential ease-out family; springs for gesture-driven / interruptible motion only. | Compatible once springs are scoped. |
| C16 | Clarifying questions | taste: ask exactly one; Impeccable shape: 2-3 per round | One question in freeform use; shape/craft follow their own cadence. | Different contexts, both kept. |
| C17 | Hero headline scale | high-end: "massive typography"; Impeccable: clamp max ≤ 6rem; taste: ≤ 2 lines, scale planned with image | All three combined: ≤ 6rem ceiling, ≤ 2 lines, sized with the image. | Compatible as limits. |

## Dropped content

| Content | Source | Reason |
|---|---|---|
| `pin` / `unpin` commands, `pin.mjs` | Impeccable | Writes `/impeccable` shortcuts into harness folders; would point at the wrong skill. |
| `cleanup-deprecated.mjs` | Impeccable | Removes old Impeccable installs; not applicable. |
| Upstream update check (`context.mjs`) | Impeccable | Would offer `npx impeccable skills update`, installing Impeccable, not this skill. Disabled with a one-line `return null`. |
| GSAP sticky-stack and horizontal-pan React code | taste 5.A-5.B | Belongs to the GSAP skills (`web-motion-scroll`). Key pitfalls kept as text in taste-rules 7. |
| Motion `whileInView` stagger code | taste 5.C | Belongs to the motion skills (`web-motion-ui`). |
| Block Library contract (Section 12) | taste | Describes files that don't exist in the source ("populated iteratively"). |
| Out-of-scope list (Section 13) | taste | This skill covers product UI too (Impeccable product register). |
| "Roll the dice" variance engine, persona text, "$150k agency" framing | high-end | Random choice conflicts with the scene-sentence process; archetypes kept as inspiration. |
| Mandatory pre-output checklist of high-end | high-end | Its items enforce the demoted mandates (C2-C5); the valid items live in taste-rules pre-flight. |
| Tailwind class names in rules | taste, high-end | Rewritten as plain CSS values so rules apply to any stack. |
| "Randomize blog dates", "same avatar" | redesign | Fake-data advice; conflicts with "no fake data" content rules. |

## Mechanical edits to copied Impeccable files

- `node .claude/skills/impeccable/scripts/` → `node $SKILL_DIR/scripts/` in all references.
- `/impeccable` → `/web-design`; prose mentions of "impeccable command / reference / skill" renamed.
- Kept on purpose: `.impeccable/` storage folder, `data-impeccable-*` attributes, `impeccable-*` markers, `IMPECCABLE_*` env vars, the live action name `impeccable`. Scripts and the live browser runtime depend on these exact strings.

## Open points: resolved

1. `live` mode: **accepted as untested**; smoke-test after install with a running dev server.
2. Scripts: **accepted**. `context.mjs`, `palette.mjs` and `detect.mjs` were run; the rest are verified after install. The unused update-check code below `context.mjs` line 189 stays for now (optional later deletion).
3. Helper agents: names stay unchanged. Install steps for both agents are in README.md.
4. Taste hard limits (20-word hero subtext, 1 eyebrow per 3 sections, quotes ≤ 3 lines): **stay hard rules**. The user's brief is the only override. Clarifying sentence added at the top of `taste-rules.md` Section 5.

## Review fixes applied

| Finding | Fix |
|---|---|
| P0: originals loading alongside this skill reintroduce resolved conflicts | README install steps turn the five originals off first |
| P1: user-facing `/impeccable` strings | `scripts/live-browser.js` (toast + DESIGN.md panel), `scripts/critique-storage.mjs` comments, `reference/critique.md`, `reference/codex.md` |
| P1: Astro `<style>` blocks not scanned | `scripts/detector/engines/regex/detect-text.mjs` `extractStyleBlocks` now includes `.astro`; tested on a sample `.astro` file |
| P2: install docs | README covers install per harness, both agents, and turning off overlapping originals |

## Follow-up edits (2026-12-03, after `web-design-styles` to `web-3d`)

| File | Change | Raised in |
|---|---|---|
| `reference/optimize.md` | FID removed (INP replaced it March 2024); the lazy-loaded "hero" example became a below-the-fold image with dimensions and an LCP note; pointer to `web-design-references` and `web-motion-performance` | `web-design-references` review |
| `reference/audit.md` | Pointer to `web-design-references` accessibility / performance references and `design_audit.py` | `web-design-references` review |
| `reference/codex.md` | Line 105: `craft.md` Step 5 → Step 4 (Build is Step 4; upstream Impeccable inconsistency). After Step D: hook to `web-design-mockups` Phase B | `web-design-mockups` review |
| `reference/animate.md` | Pointer to the four motion skills | `web-motion-ui` to `web-motion-libraries` |
| `reference/taste-rules.md` Section 7 | "the GSAP skills (`web-motion-scroll`)" → `web-motion-scroll` | `web-motion-scroll` |
| `SKILL.md` | Companion skills table (8 sibling skills) | All |

