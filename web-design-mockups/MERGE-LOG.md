# Merge log: web-design-mockups (`web-design-mockups`, mock-ups as images first)

How this skill was built. Status: **released 2026-12-03.**

## Sources (all three ranked skills of `web-design-mockups`)

| Rank | Source | Location | Size | License |
|---|---|---|---|---|
| 1 | imagegen-frontend-web | `imagegen-frontend-web` (Leonxlnx/taste-skill `skills/imagegen-frontend-web`) | 987 lines | MIT |
| 2 | image-to-code | `image-to-code` (taste-skill `skills/image-to-code-skill`) | 1,228 lines | MIT |
| 3 | brandkit | `brandkit` (taste-skill `skills/brandkit`) | 798 lines | MIT |

Not merged: `imagegen-frontend-mobile` (`mobile (not included)`, mobile).

## Structure decision

The two website sources overlap heavily: about half of image-to-code repeats imagegen-frontend-web (variation engine, hero rules, anti-slop, section packs, density, consistency). Split by job instead of by source:
- **Generating comps** → `reference/section-comps.md` (imagegen-frontend-web + image-to-code's generation rules)
- **Analyzing comps and building** → `reference/image-to-code.md` (image-to-code's analysis, extraction, anti-drift)
- **Brand boards** → `reference/brandkit.md`

Both website files are integrated into `web-design`'s existing image flow (`codex.md` Steps A-F and `craft.md`), which already owned the gates.

## Conflicts and resolutions

| # | Conflict | Sources | Resolution |
|---|---|---|---|
| M1 | Image count: 6-12 section images immediately vs 1-3 directional mocks first | imagegen, image-to-code vs `codex.md` Step C | Two phases: Phase A 1-3 direction mocks → approval → Phase B one image per section of the approved direction. |
| M2 | "Do not ask unnecessary follow-up questions"; generate and build in one go | imagegen §19, image-to-code §36 | `web-design` gates stay: shape brief, direction questions, palette, mock approval. |
| M3 | "Visually faithful to the image, not inspired by" vs "north star, not a screenshot to trace" | image-to-code §26 vs `codex.md` Step E | Faithful to composition, hierarchy, density, spacing logic, motifs; never rasterized UI text; semantics and states built properly. |
| M4 | "Never crop old images" vs crops passed to the asset producer | image-to-code §5 vs `codex.md` Step F | Different jobs: for analysis, regenerate instead of cropping; for raster asset production, crops stay allowed (the producer regenerates clean assets). |
| M5 | Theme paradigms "cream / paper" light mode, "bone, sand, taupe" neutral | imagegen §2, image-to-code §12 | Cream band replaced with true off-white / brand-tinted (`web-design` ban). |
| M6 | Font styles "Satoshi-like, Clash-like..." | imagegen §2 | Kept as prompt descriptions; real fonts via `brand.md`. |
| M7 | Signature components "infinite marquee", "oversized metrics strip" while the same skill bans marquee and KPI slop | imagegen §2 vs §8 | Marquee max one per page; metrics only with real data. |
| M8 | "Staggered float-up energy" motion cue | imagegen, image-to-code | Allowed for one group only (uniform entrance is a `web-design` tell). |
| M9 | Two dial sets (taste's 3 dials vs 8 image dials) | taste-rules vs imagegen §1, image-to-code §1 | Reuse `web-design`'s 3 dials, add 4 image-only dials; LAYOUT_VARIATION and SPACING_GENEROSITY folded in. |
| M10 | Hero headline "5-10 words" / "1-3 lines" | imagegen §4, image-to-code §14 | Within `taste-rules.md`: ≤ 2 lines at desktop, subtext ≤ 20 words, ≤ 4 hero text elements. |
| M11 | Extracted text used directly as copy | image-to-code §21 | Treated as draft: copy self-audit, spelling, no invented testimonials, logos, numbers. |
| M12 | Extracted colors used directly | image-to-code §25 | Snap to the confirmed palette tokens, re-check contrast. |
| M13 | Comps may contain banned patterns | (gap) | Comp never overrides `web-design`; fixed in code and reported. |
| M14 | Glass as a material option | imagegen §13 | Only per `web-design-styles` `glass.md`. |
| M15 | No harness check (Codex-only wording) | image-to-code | Explicit: native image generation required; otherwise skip in one line (`codex.md` rule). |
| B1 | Generated logos presented as finished | brandkit | Added: concept only; vector redraw and trademark search before use. |
| B2 | Category → symbol table used directly | brandkit | Kept as territory map; picking straight from the row is the category reflex. |
| B3 | "Warm ivory" (light editorial), "ivory" (luxury), "black + lilac + soft purple", "black + red + cream + blue" | brandkit | Cream band and Lila rule: replaced or gated on a brand reason. |
| B4 | "Lilac glow" voice mode | brandkit | Only if the brand is purple. |
| B5 | "One highlighted word" detail | brandkit | Fine on a board; banned in website headlines. |
| B6 | "Compliance → dog" symbol | brandkit | Dropped from the table (arbitrary). |

## Dropped or condensed

| Content | Source | Reason |
|---|---|---|
| Duplicate sections (variation engine, hero, anti-slop, density, packs, consistency) | image-to-code | Same as imagegen-frontend-web; merged once in `section-comps.md`. |
| Repeated "do not be lazy with image count" paragraphs | image-to-code §3, §4, §18, §36, §38 | Kept once as a rule. |
| Example "make a hero for an AI startup → 1 image" | imagegen §20 | Rewritten for the two-phase flow. |
| Persona text ("elite art director") | all | Not instruction. |

## Found in web-design (not changed here)

Follow-up for `web-design`, next time `web-design` is changed: add a one-line hook in `codex.md` after Step D pointing to `web-design-mockups` Phase B (when installed).


`web-design/reference/codex.md` line 105 says "return to `craft.md` Step 5 (Build to Production Quality)", but Build is Step 4 in `craft.md` (Step 5 is Iterate Visually). Upstream Impeccable inconsistency. Add to the `web-design` follow-up list; fix when `web-design` is next changed.

## Verification

Text only: no image generation was available in the build environment, so none of the flows were run. `SKILL.md` front matter checked.

## Open points: resolved

1. **Two-phase flow stays.** Phase B is on by default, with a single-section skip, an explicit user opt-out ("build from the approved direction mock") and a thinned set for small briefs, never a silent skip. Phase B now ends with a light confirm before analysis.
2. **Logo note tightened:** a generated logo is an exploration artifact only; never hand the raster to a client or treat it as the brand mark.
3. **End-to-end smoke required before install.** Run once in a harness with native image generation: shape → `codex.md` A-D → Phase B → extraction → start of build. The user chose to install first (2026-12-03) and run the test later. Record the run here; if it fails, fix or roll back (originals are in `~/.agents/skills-disabled/`).

## Review fixes applied

| Finding | Fix |
|---|---|
| Phase B optional / weak gate | `section-comps.md` Section 1: default-on, explicit opt-out, thinning rule, light confirm; mirrored in `SKILL.md` and `image-to-code.md` Section 1 |
| Logo raster could be treated as final | `brandkit.md` legal limits: exploration-artifact sentence |
| Hero line budget led with "1-3 lines" | Now leads with the `taste-rules.md` ≤ 2-line cap |
| Section 2 vs Section 6 pack defaults unclear | Section 2 gives the count order (user → shape brief → fallback counts); Section 6 packs only name sections for a fallback count |

## Smoke test log

| Date | Harness | Result |
|---|---|---|
| 2026-12-03 | none | **Not run, and not possible right now:** no harness with native image generation was available. Until a harness with an image tool is available, the skill's image steps self-skip with a one-line notice (SKILL.md "Needs native image generation"), and `web-design` builds from the brief. |

## Follow-up status (2026-12-03)

The `web-design` follow-ups raised here were applied; see `web-design/MERGE-LOG.md` "Follow-up edits".
