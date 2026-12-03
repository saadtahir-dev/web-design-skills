# Style: editorial minimalism ("document style")

Merged from `minimalist-ui` (Leonxlnx/taste-skill `skills/minimalist-skill`, MIT). Rewritten to sit under the `web-design` skill: its bans, typography procedure and pre-flight still apply. Changes from the source are marked **[merged]** and logged in `MERGE-LOG.md`.

**What it is:** ultra-flat, document-like interfaces in the spirit of top workspace and docs tools. Near-monochrome palette, strong typographic contrast, generous whitespace, hairline structure, color used only for meaning.

**Fits:** docs and knowledge products, developer tools, calm B2B, studios and consultancies that want to read as precise and quiet, editorial content.
**Wrong for:** image-led consumer brands (hotels, food, fashion), playful or loud brands, anything whose brand color must carry the page (use a Committed or Drenched strategy instead).

**Lane warning:** this is a well-worn aesthetic lane. Before choosing it, pass `web-design`'s second-order reflex check: say why this brand is document-shaped. "Calm and premium" alone is not a reason.

---

## 1. Bans specific to this style

On top of `web-design` absolute bans:
- No heavy drop shadows. Shadows are effectively absent, or ultra-diffuse and very low opacity (alpha < 0.05).
- No saturated or primary-color backgrounds on large areas or sections.
- No gradients, no neon, no decorative glass. Glass is allowed only where `glass.md` allows it: nav bar, overlays, controls over media. Keep it subtle in this style.
- No pill radius on large containers, cards or primary buttons.
- No emoji anywhere (code, markup, copy, alt text).

## 2. Typography

- Fonts are chosen with `web-design`'s `brand.md` procedure **[merged]**. The source's suggestions included reject-listed fonts (Newsreader, Playfair Display, Instrument Serif); they are removed.
- Shape of the system:
  - **Sans** for body, UI and buttons: a clean grotesk or neo-grotesk with some character, or the platform's system UI stack when the brand is utilitarian.
  - **Optional editorial serif** for hero headings and pull quotes only, when the brand has a reason for it (`taste-rules.md` serif discipline). Tight tracking (-0.02em to -0.04em) and line-height around 1.1.
  - **Optional monospace** for code, keystrokes and true metadata. Only if the product is technical; otherwise mono reads as costume.
- Body line-height ~1.6. Body text color: a deliberate near-black (see `web-design` Color: black is a decision); secondary text a mid-gray that still passes 4.5:1. **[merged]** The source's secondary gray `#787774` measures 4.48:1 on white, just failing; darken it (around `#6F6E6A` or deeper) and re-check.

## 3. Color: monochrome plus spot pastels

Color is scarce and semantic.
- **Canvas:** white, or an off-white at chroma 0 (or a hair toward the brand hue). **[merged]** The source's warm "bone" off-whites (`#F7F6F3`, `#FBFBFA`) sit in `web-design`'s banned cream band; don't default to them.
- **Card surface:** white or one step off the canvas.
- **Hairlines and dividers:** very light gray (~`#EAEAEA`) or `rgba(0,0,0,0.06)`.
- **Accents:** desaturated, washed-out pastels used only for tags, inline code backgrounds, status, and small icon backgrounds. Always pair the pale fill with a dark text tone of the same hue and check 4.5:1. Example pairs (derive your own from the brand hue rather than copying these):

| Role | Fill | Text |
|---|---|---|
| Red / error | `#FDEBEC` | `#9F2F2D` |
| Blue / info | `#E1F3FE` | `#1F6C9F` |
| Green / success | `#EDF3EC` | `#346538` |
| Yellow / warning | `#FBF3DB` | `#956400` |

Strategy in `web-design` terms: **Restrained.**

## 4. Components

- **Bento grids:** asymmetric CSS Grid; cards with a 1px hairline border; radius 8-12px max; generous padding (24-40px). Exactly as many cells as items, with real variation in at least 2-3 cells (`taste-rules.md`).
- **Primary button:** solid near-black fill, white text, small radius (4-6px), no shadow. Hover: subtle shift to a lighter ink; press: `scale(0.98)`.
- **Tags and badges:** pill radius (allowed for small elements), very small text, pastel fill. Uppercase with slight tracking is allowed here because these are ≤ 4-word labels.
- **Accordions:** no boxes; items separated by one bottom hairline; a sharp `+` / `−` toggle icon. Consider an inline list first (`taste-rules.md` component tells).
- **Keyboard shortcuts:** real `<kbd>` elements styled as keys: hairline border, 4px radius, off-white fill, monospace.
- **Window frame for product shots:** a minimal frame (white top bar, three small light-gray dots) may wrap a **real screenshot or real component**. **[merged]** Never wrap div-built fake UI in it (`taste-rules.md`: div-based fake screenshots are banned).
- **Layout:** large vertical spacing between sections (6-8rem); main text column ~56-64rem max.

## 5. Icons and imagery

- **Icons:** the project's existing set wins (`web-design`). Greenfield for this style: Phosphor (bold or fill weights) or Radix Icons, one stroke weight throughout. Avoid Lucide / Feather / default Heroicons, which read as defaults here.
- **Illustration (optional):** monochrome continuous-line ink drawings on white, each with one offset geometric shape filled with a muted pastel.
- **Photography:** high quality, slightly desaturated, warm-leaning; never oversaturated stock. Real assets or verified URLs per `web-design` (`brand.md` Imagery). **[merged]** No picsum in shipped pages.
- **Depth in empty sections (optional):** **[merged]** the source required ambient depth in every section; it's now an option. Choices: a very low-opacity full-width photo, a soft radial light (alpha ~0.03), or a minimal line pattern. Plain white space is also a valid answer in this style.

## 6. Motion: quiet

Motion should feel present but never noticed. **[merged]** The source animated every major block and staggered every list; under `web-design` that is the uniform-reveal tell. Use:
- **One orchestrated entrance** (the hero, or the first meaningful block): `translateY(12px)` + opacity over ~600ms, `cubic-bezier(0.16, 1, 0.3, 1)`, via IntersectionObserver. Content visible by default; the reveal only enhances it.
- **Staggers only inside one group where order matters** (a feature list), ~60-80ms steps.
- **Hover:** card shadow from none to `0 2px 8px rgba(0,0,0,0.04)` over 200ms; buttons `scale(0.98)` on `:active`.
- **Ambient (optional, hero only):** one very slow radial blob (20s+, alpha 0.02-0.04) on a fixed, `pointer-events: none` layer. Stops under reduced motion.
- Transform and opacity only; `will-change` only while animating; every animation has a reduced-motion fallback.

## 7. Build order

1. Macro whitespace and the text column width.
2. Type hierarchy and the monochrome tokens (as CSS custom properties).
3. Hairline structure: every card, divider and border uses the one hairline token.
4. Components and states.
5. Imagery.
6. The single entrance moment, then hover and press feedback.
7. `web-design` pre-flight (`taste-rules.md` Section 9).
