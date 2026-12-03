# From comps to code: analysis, extraction and faithful build

Merged from `image-to-code` (Leonxlnx/taste-skill, MIT). Its generation rules (variation engine, section count, hero rules, anti-slop) moved into `section-comps.md`; this file keeps the analysis and implementation half. Changes marked **[merged]**.

Runs after `codex.md` Step D (direction approved) and Phase B section comps. Feeds `codex.md` Steps E-F and then `craft.md`'s build step.

---

## 1. Order of work [merged]

The source said: generate images, analyze, implement, and "do not ask unnecessary follow-up questions". Under `web-design` the user gates stay:

1. Shape brief confirmed (`shape.md`).
2. Direction questions answered, palette confirmed (`codex.md` Steps A-B).
3. Direction mocks generated and one approved (`codex.md` Steps C-D; `section-comps.md` Phase A).
4. Section comps for the approved direction (`section-comps.md` Phase B), with a light confirm that they match the approved direction.
5. **Analysis and extraction** (this file, Sections 3-5).
6. Mock fidelity inventory and asset production (`codex.md` Steps E-F).
7. Build (`craft.md`), then visual iteration against the comps.

Image-first is the default for visually led work (hero, landing page, redesign, portfolio, "make it more modern"). Code-first is fine for technical tasks, bug fixes, or when the user already supplied a precise design system.

Without native image generation in the harness, state in one line that the image step is skipped and build from the brief (`codex.md` rule). Don't ask the user to install tools.

## 2. Generate enough, readable images

- Better too many clear images than too few compressed ones; better one clear image per section than one unreadable board.
- A complex section gets its main comp plus optional **detail images**: a closer hero for headline / subhead / CTA; pricing cards; testimonials; nav / header; feature cards or UI panels; footer or CTA; a typography-and-spacing-focused render.
- **Don't crop old images to inspect detail.** Crops of a larger board distort spacing, type-scale relationships, margins and proportions. Generate a fresh standalone image of that section in the same design language (palette, type mood, button style, radius, image treatment) with larger text and clearer structure. It's the same design, rendered for extraction. **[merged]** Crops for *raster asset production* in `codex.md` Step F are a different job and remain allowed: the asset producer regenerates clean assets from them.

## 3. Analysis: treat each comp as a spec

For every comp, record calmly and specifically (not vibe words):
- what the section is and its visual priority
- readable text (headline, subhead, CTA labels, section titles, nav, pricing labels, feature names, testimonial names and roles)
- typography: size and weight relationships, line count and wrapping, line-height and tracking feel, serif vs sans, display vs body contrast, heading rhythm, CTA text scale, calm vs aggressive type
- spacing: headline-to-subhead, text-to-button, between cards, section top/bottom, side gutters, card padding, image-to-text, nav spacing, overall cadence (logic, not pixel OCR)
- buttons and components: size, shape, radius, fill vs outline, icons, hierarchy, card structure, badges, dividers, shadows, borders, inputs, hover-implied mood
- color: background, panels, accents, button fills, text hierarchy, border logic, shadow mood, image grade, gradient intensity
- structure: grid, alignment, section order, density, motifs that define the language, image frames and aspect ratios
- **what is still unclear**: generate a detail image or a fresh section render before coding

## 4. Extracted text goes through the copy rules [merged]

Generated images invent copy, and image models misspell. Use extracted text as a draft only: run `taste-rules.md` Section 6.B copy self-audit and `web-design` Copy rules (no buzzwords, no em dashes, verb + object buttons, one label per CTA intent), fix spelling, and replace invented facts, numbers, testimonials, names and logos with real content or labeled placeholders. Never ship a fabricated testimonial or client logo.

## 5. Extracted values go through the system [merged]

- **Colors:** sample from the comp, then snap to the confirmed palette tokens and check contrast. Image renders shift colors; the confirmed palette is the contract.
- **Type:** match the observed relationships (scale steps, weights, tracking) with the fonts chosen via `brand.md`; don't guess a font from pixels.
- **Spacing:** map observed rhythm onto the token scale (`web-design-references` `tokens.md`).
- **Anything that breaks a `web-design` ban** in the comp (gradient text, side-stripe borders, eyebrow on every section, glass on content, fake metrics) is fixed in code and mentioned in the handoff. The comp doesn't override the rules.

## 6. Build faithfully

Goal: visually faithful to the approved comps, translated into real semantic frontend; not "loosely inspired". **[merged]** Balanced with `codex.md`: the mock is a north star for composition, hierarchy, density, atmosphere and signature motifs, not a screenshot to trace. Never rasterize UI text; keep semantics, states and accessibility.

Preserve: layout logic, spacing rhythm, section order, text/image balance, typography mood, component style, overall cleanliness.

### Anti-drift
The common failure: strong comps, generic code. Don't:
- simplify into default templates or generic rows
- compress generous spacing into dense layout
- replace strong typography with plain hierarchy
- drop the page's visual identity for convenience
- merge distinct sections into a repeated pattern that wasn't in the comps
- reintroduce nested boxes the analysis removed
- swap the hero composition or visual driver after approval without sign-off

### Structural cleanliness
- **No box-in-box-in-box:** no giant rounded section wrappers, cards inside cards inside cards, dashboard-like compartments without purpose. Prefer open layouts, whitespace, fewer and stronger containers, one primary framing move.
- **No micro-UI clutter:** unnecessary pills, pseudo-system markers, fake control labels, code-like tags, meaningless metadata rows, filler chips, badges everywhere.
- **First view on a small laptop:** clear headline, readable support text, visible CTA, one balanced focal point; don't try to show the whole product above the fold.
- **Media in fixed frames:** consistent aspect ratios and radii across similar modules.

### Missing details
Resolve in this order: preserve the visible design language → layout and spacing logic → component family → mood and polish level → generate a detail image → regenerate the section → only then pick the most implementation-friendly faithful option. Don't fill gaps with generic defaults too early.

## 7. Check before handing off

1. Was the design generated first (when available) and every image analyzed?
2. Was every unreadable detail regenerated rather than cropped or guessed?
3. Were typography, spacing, components and colors extracted and mapped to tokens?
4. Did copy and invented content go through the copy rules?
5. Does the build match the comps' composition, hierarchy, density and signature motifs?
6. Are nested boxes and micro-UI clutter gone; is the first view clean on a small laptop?
7. Did any comp element conflict with `web-design` rules, and is the fix noted?
8. Then continue with `craft.md` visual iteration: screenshots at mobile, tablet and desktop compared against the comps.
