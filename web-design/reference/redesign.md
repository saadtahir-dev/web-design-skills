# Redesign protocol

Merged from `design-taste-frontend` Section 11 and `redesign-existing-projects` (both Leonxlnx/taste-skill, MIT). Load whenever the target is an existing site or app. Getting the mode wrong is the biggest source of bad redesign output.

Pairs with: `critique.md` (UX scoring), `audit.md` (technical checks), `document.md` (capture the current visual system as DESIGN.md before changing it).

---

## 1. Detect the mode (first action)

* **Greenfield:** no existing site, or the user approved a full overhaul including brand. Use the normal flow.
* **Redesign, preserve:** modernize without breaking the brand. Audit first, extract brand tokens, evolve gradually. Dials: match existing, motion +1.
* **Redesign, overhaul:** new visual language on existing content. Treat visuals as greenfield; preserve content, IA and SEO. Dials: variance +2, motion +2, density matches.

If ambiguous, ask once: *"Should this redesign preserve the existing brand, or are we starting visually from scratch?"*

### Decision tree
* IA, content and SEO sound → **targeted evolution** (levers 1-4 below). Roughly 70% of the value at 40% of the risk.
* Visual debt is structural (broken IA, no design system, broken mobile) → **full redesign** with strict content preservation.
* The brand itself is changing → **greenfield**.

---

## 2. Scan and audit before touching

### 2.A Scan
Read the codebase: framework, styling method (Tailwind version, vanilla CSS, CSS modules...), component structure, tokens, icon set, fonts, image pipeline. If no DESIGN.md exists, run `document` first.

### 2.B Record the current state
* **Brand tokens:** primary / accent colors, type stack, logo treatment, radii.
* **Information architecture:** page tree, primary nav, key conversion paths.
* **Content blocks:** what exists, what does work, what's filler.
* **Patterns to preserve:** signature interactions, recognizable hero, copy voice.
* **Patterns to retire:** AI tells (`taste-rules.md` Section 8 and SKILL.md bans), broken layouts, dead links, generic stock imagery, performance traps.
* **Dial reading** of the existing site: that's the starting point, not the baseline.
* **SEO baseline:** ranking pages, meta titles, structured data, OG cards. SEO migration is the number one redesign risk.

### 2.C Audit checklist
List every hit, then fix by priority (Section 4). Items already covered by SKILL.md or `taste-rules.md` are not repeated.

**Typography**
* Browser-default fonts or a reflex font everywhere → run the brand.md font procedure.
* Headlines lack presence → larger display size, tighter tracking (floor -0.04em), tighter line-height.
* Only 400 and 700 weights → add 500/600 for finer hierarchy.
* Proportional numbers in data → `font-variant-numeric: tabular-nums`.
* No tracking adjustments → negative for large display, positive for small caps/labels.
* All-caps subheaders everywhere → sentence case, italics or small caps.
* Orphans → `text-wrap: balance` (headings) / `pretty` (prose).

**Color and surfaces**
* Clashing or extra accents → one color strategy, applied consistently.
* Warm and cool grays mixed → one gray family.
* Generic black `box-shadow` → shadows tinted to the surface hue, one light direction.
* Random dark section in a light page (or reverse) → one theme (theme lock).
* Flat, empty sections → real imagery, considered texture, or a stronger type composition. **[merged]** Texture (grain, noise, mesh) is an option, not a requirement; add it only when it fits the brand.

**Layout**
* Everything centered and symmetric → offset, mixed aspect ratios, left-aligned headers (per dials).
* Three equal feature cards → zigzag (max 2), asymmetric grid, horizontal scroll, or masonry.
* `height: 100vh` → `min-height: 100dvh`.
* No max-width container → ~1200-1440px.
* Equal-height cards forced by flex → allow variable heights where content varies.
* One radius on everything → radius system with concentric inner/outer radii.
* Identical top/bottom padding → adjust optically (bottom often slightly larger).
* Misaligned CTAs and feature lists across columns → align shared elements.

**Interactivity and states**
* Missing hover, active, focus-visible, loading, empty, error states → add them (`taste-rules.md` Section 4).
* Zero-duration state changes → 150-300ms transitions with ease-out curves.
* No current-page indicator in nav → add one.
* Instant anchor jumps → `scroll-behavior: smooth` (inside `prefers-reduced-motion: no-preference`).
* Layout-property animations → transform / opacity.

**Code quality**
* Div soup → semantic landmarks (`nav`, `main`, `article`, `section`, `aside`).
* Inline styles mixed with classes → move into the project's styling system.
* Hard-coded pixel widths → relative units and max-widths.
* Missing or useless alt text → describe meaningful images; `alt=""` only for decorative ones.
* Arbitrary z-index (`9999`) → semantic z-index scale.
* Commented-out dead code and debug artifacts → remove.
* Imports not in the dependency file → fix or install deliberately.
* Missing `<title>`, meta description, `og:image`, social tags → add.

**Strategic omissions (what AI forgets)**
* Privacy and terms links in the footer.
* A way back from every page; no dead-end flows.
* A designed 404 page.
* Client-side form validation with inline errors.
* A skip-to-content link.
* A cookie consent banner if the jurisdiction requires it.
* A branded favicon.

---

## 3. Preservation rules (never silently)

Never change without explicit user approval:
* URL structure / route slugs and anchor IDs.
* Primary nav labels.
* Form field names or order (breaks analytics and autofill).
* Brand logo or wordmark.
* Existing legal, consent or cookie copy.
* Analytics event names, button IDs, section IDs that tracking depends on.

Also:
* Keep the existing brand colors before applying any color rule. A purple brand stays purple.
* Keep the copy voice unless a rewrite was asked for. Visual modernization is not a content rewrite.
* Never regress existing accessibility wins (focus states, alt text, keyboard nav, contrast).
* Identity preservation beats the reflex-reject lists: committed brand fonts and colors stay.

---

## 4. Fix priority (modernization levers)

Apply in order; stop when the brief is satisfied:
1. **Typography refresh:** biggest lift per unit of risk.
2. **Spacing and rhythm:** section padding, vertical rhythm, container.
3. **Color recalibration:** unify neutrals, clean up accents, keep the brand color.
4. **Hover, active and focus states:** makes it feel alive.
5. **Motion layer:** dial-appropriate micro-interactions on existing components.
6. **Replace generic components:** swap tells for considered patterns.
7. **Loading, empty, error states:** makes it feel finished.
8. **Hero and key-section recomposition** (vocabulary in `premium-techniques.md`).
9. **Full block replacement:** only when a block is unsalvageable.

---

## 5. Working rules

* Work with the existing stack. Do not migrate frameworks or styling libraries.
* Do not break existing functionality. Build and check after every change.
* Check the dependency file before importing anything new. Check the Tailwind major version before touching its config.
* No framework present → vanilla CSS.
* Keep changes small and reviewable: targeted improvements over big rewrites.
