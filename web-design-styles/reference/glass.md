# Material: glass (frosted and liquid)

Merged from `glassmorphism` (iart-ai/web-animation-skills, MIT): its SKILL.md and `references/glass-recipes.md`, deduplicated into one file. Changes from the source are marked **[merged]** and logged in `MERGE-LOG.md`.

Glass is a **material**, not a full page style: it combines with a page style (for example a subtle glass navbar on a minimalist page). It is never allowed with industrial brutalism, which bans translucency.

---

## 0. Where glass is allowed [merged]

The source offered frosted cards, sidebars, glass grids and glass heroes. `web-design` (MERGE-LOG C4, `design-systems.md` Section 6) and this collection's rule settle it: glass on the navigation layer, overlays and controls over media; never on content. A hero panel is content. Combined rule:

| Allowed | Not allowed |
|---|---|
| Sticky / floating nav bars, toolbars, tab bars | Grids or lists of glass cards |
| Overlays: modals, sheets, popovers, menus, the open mobile nav | Glass on body content, articles, forms in the page flow |
| Controls floating over media (video, photo, map) | Glass on glass (stacked frosted layers) |
| | Glass hero panels or any glass carrying page content |
| | Glass over a flat color (nothing to frost: it just looks gray) |

Keep the count small: a few glass elements per screen at most.

`web-design/reference/design-systems.md` Section 6 holds a labeled **Apple Liquid Glass web approximation** skeleton. This file is the detailed version; label any "liquid glass" on the web as an approximation, not Apple's material.

---

## 1. The four ingredients

A panel needs all four, or it reads as a plain translucent box:
1. **Frost:** `backdrop-filter: blur()` plus `saturate()` so backdrop color survives the blur.
2. **Translucency:** a background with alpha ~0.08-0.18. Never fully opaque, never fully clear.
3. **Edge of glass:** a hairline border brighter than the fill, ideally lit top-left and dim bottom-right.
4. **Depth:** layered `box-shadow`: an ambient drop to float it, an inset top highlight and an inset bottom shade to round it.

```css
.glass {
  background: rgb(255 255 255 / 0.12);                 /* translucency */
  backdrop-filter: blur(16px) saturate(160%);          /* frost */
  -webkit-backdrop-filter: blur(16px) saturate(160%);  /* Safari still needs the prefix */
  border-radius: 20px;
  border: 1px solid rgb(255 255 255 / 0.25);           /* edge */
  box-shadow:
    0 8px 32px rgb(0 0 0 / 0.25),                      /* float */
    inset 0 1px 0 rgb(255 255 255 / 0.35),             /* top highlight */
    inset 0 -1px 0 rgb(0 0 0 / 0.12);                  /* bottom shade */
}
```

**Tiers**
- Light frost (UI chrome over content): `blur(8-12px)`, alpha 0.08-0.14.
- Heavy frost (modal, sheet, login): `blur(24-40px)`, alpha 0.10-0.18.
- Dark glass: fill `rgb(0 0 0 / 0.3)`, softer top highlight.

`backdrop-filter` only blurs what is **behind** the element. It needs a busy backdrop (image, gradient, video); over a flat color there is nothing to frost.

Radius: follow the page's shape lock (`taste-rules.md`). Nested elements use concentric radii.

---

## 2. Specular edge ring

A flat border is dead. A masked 1px ring with a lit corner reads as curved glass under a light.

```css
.glass { position: relative; isolation: isolate; }
.glass::before {
  content: "";
  position: absolute;
  inset: 0;
  border-radius: inherit;
  padding: 1px;                                   /* ring thickness */
  background: linear-gradient(135deg,
    rgb(255 255 255 / 0.7), rgb(255 255 255 / 0) 40%,
    rgb(255 255 255 / 0) 60%, rgb(255 255 255 / 0.25));
  -webkit-mask: linear-gradient(#000 0 0) content-box, linear-gradient(#000 0 0);
  -webkit-mask-composite: xor;
          mask-composite: exclude;
  pointer-events: none;
}
```

## 3. Anti-banding grain

Heavy blur over smooth gradients shows stepped color bands. A faint inline noise tile dithers them away. Keep opacity ≤ 0.06, or it reads as texture.

```css
.glass::after {
  content: "";
  position: absolute;
  inset: 0;
  border-radius: inherit;
  pointer-events: none;
  opacity: 0.04;
  mix-blend-mode: overlay;
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='120' height='120'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='2'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)'/%3E%3C/svg%3E");
}
```

**[merged]** `web-design` puts page-wide grain only on a fixed overlay. This grain is scoped to the glass element itself, which is fine because glass elements are few and usually fixed.

---

## 4. Motion: animate the glass, not the geometry

Animate the material's qualities (frost deepening, highlight brightening, the panel lifting) so it reads as the surface leaning into the light.

**[merged]** Curves: the source used `ease`; `web-design` uses the exponential ease-out family.

```css
.glass {
  transition:
    background 0.4s cubic-bezier(0.16, 1, 0.3, 1),
    box-shadow 0.4s cubic-bezier(0.16, 1, 0.3, 1),
    transform 0.4s cubic-bezier(0.16, 1, 0.3, 1),
    backdrop-filter 0.4s cubic-bezier(0.16, 1, 0.3, 1);
}
@media (hover: hover) and (pointer: fine) {
  .glass:hover {
    backdrop-filter: blur(24px) saturate(180%);
    -webkit-backdrop-filter: blur(24px) saturate(180%);
    background: rgb(255 255 255 / 0.18);
    transform: translateY(-4px);
    box-shadow: 0 16px 48px rgb(0 0 0 / 0.3), inset 0 1px 0 rgb(255 255 255 / 0.5);
  }
}
```

**Cost:** animating the blur radius is the most expensive thing here (the backdrop is re-blurred every frame). If hover janks, animate only `transform`, `box-shadow` and `background`, and snap or barely change the blur.

**Entrance (frost resolving from clear)** with `@starting-style`:

```css
.glass[data-enter] {
  transition:
    opacity 0.5s cubic-bezier(0.16, 1, 0.3, 1),
    backdrop-filter 0.6s cubic-bezier(0.16, 1, 0.3, 1),
    transform 0.5s cubic-bezier(0.16, 1, 0.3, 1);
}
@starting-style {
  .glass[data-enter] {
    opacity: 0;
    backdrop-filter: blur(0px) saturate(100%);
    transform: translateY(16px) scale(0.98);
  }
}
```

Use it for overlays opening (modal, sheet, menu). Not as a reveal on every panel.

**Specular sweep:** a skewed glint moving across the surface. **[merged]** Run it on hover, or once when an overlay opens. Never as a perpetual ambient loop (`taste-rules.md`: no perpetual loops on informational content).

```css
.glass .sweep { position: absolute; inset: 0; border-radius: inherit; overflow: hidden; pointer-events: none; }
.glass .sweep::before {
  content: "";
  position: absolute;
  inset-block: 0;
  inset-inline-start: 0;
  width: 50%;
  background: linear-gradient(105deg, transparent, rgb(255 255 255 / 0.35), transparent);
  transform: translateX(-120%) skewX(-15deg);
}
@media (hover: hover) and (pointer: fine) {
  .glass:hover .sweep::before { animation: sweep 1.2s cubic-bezier(0.16, 1, 0.3, 1) both; }
}
@keyframes sweep { to { transform: translateX(260%) skewX(-15deg); } }
```

**[merged]** The source animated `left` (a layout property); this version moves the glint with `transform`.

---

## 5. Liquid glass: SVG refraction

Bends what's under the panel like a thick, slowly moving lens: `feDisplacementMap` driven by animated `feTurbulence`, applied with `filter` (it distorts the element's own rendering), layered over a light `backdrop-filter` frost.

```html
<svg width="0" height="0" style="position:absolute" aria-hidden="true" focusable="false">
  <filter id="liquid-glass">
    <feTurbulence type="fractalNoise" baseFrequency="0.008 0.012" numOctaves="2" seed="3" result="noise">
      <animate attributeName="baseFrequency" dur="18s"
               values="0.008 0.012; 0.012 0.008; 0.008 0.012" repeatCount="indefinite"/>
    </feTurbulence>
    <feDisplacementMap in="SourceGraphic" in2="noise" scale="22" xChannelSelector="R" yChannelSelector="G"/>
  </filter>
</svg>
```

```css
.liquid {
  backdrop-filter: blur(6px) saturate(150%);
  -webkit-backdrop-filter: blur(6px) saturate(150%);
  filter: url(#liquid-glass);
}
```

**Knobs**
- `scale` = refraction strength: 8-14 subtle, 20-30 pronounced, > 40 molten.
- Lower `baseFrequency` = larger, slower waves; higher = tight ripples.
- Keep `dur` long (12-20s) so it breathes rather than shimmers.

`filter` distorts the element's own content, so keep text **out** of the refracting layer (put the copy in a sibling layer above it) or the text warps.

**Cost:** displacement filters are heavy and can force slow rendering paths. One element at most (an overlay or a control over media), never a grid, never on content. Test on a mid-range laptop; fall back to plain frost if frames stutter.

---

## 6. Performance

- Each `backdrop-filter` element re-samples and blurs everything behind it. Limit the count; a dozen on screen tanks scroll FPS.
- Promote heavy glass to its own layer (`transform: translateZ(0)` or `will-change: transform`) and remove `will-change` after animating.
- No stacked glass: nested blur re-blurs the blur.
- Prefer animating `transform`, `opacity`, `box-shadow` over the blur radius; keep any blur delta small.
- Very large radii (> 40px) over large areas are the worst case. Cap radius and panel size.

---

## 7. Accessibility (non-negotiable)

Glass is decoration. Content on it must stay legible, and the effect must be defeatable.

**[merged]** The source's fallback colors were fixed navy values; use the page's own surface tokens instead.

```css
@media (prefers-reduced-transparency: reduce) {
  .glass {
    background: var(--surface-solid);       /* the page's opaque surface token */
    backdrop-filter: none;
    -webkit-backdrop-filter: none;
  }
  .glass::after { display: none; }          /* drop grain */
}
@media (prefers-reduced-motion: reduce) {
  .glass, .glass .sweep::before { transition: none; animation: none; }
  .liquid { filter: none; }                 /* stop the refraction */
}
@supports not ((backdrop-filter: blur(1px)) or (-webkit-backdrop-filter: blur(1px))) {
  .glass { background: color-mix(in oklch, var(--surface-solid) 88%, transparent); }
}
```

**Contrast over busy backdrops:** translucent panels over photos can drop text below WCAG.
- Put a contrast floor under the text: a semi-opaque scrim or darkening gradient inside the panel.
- Optionally `text-shadow: 0 1px 2px rgb(0 0 0 / 0.4)` on body text.
- Verify ≥ 4.5:1 body and ≥ 3:1 large text against the **brightest** region of the backdrop, not the average.

`prefers-reduced-transparency` support is uneven across browsers; the `@supports` fallback and the contrast floor are what actually protect users.

---

## 8. Verify

### In a real project
Screenshot the glass element at rest, hovered and (for overlays) open, over the real backdrop, in both themes if the page has both. Check:
1. It reads as glass: blur and edge highlight visible, shadow floats it, no banding.
2. Text contrast holds over the brightest backdrop region.
3. Reduced transparency gives a solid, readable panel; reduced motion stops sweep and refraction.
4. Count is small; no stacked glass; scrolling stays smooth.
5. Safari: the `-webkit-` prefix is present.

### Standalone demo (one HTML file)
For a self-contained glass demo, deliver one HTML file that opens directly: a busy backdrop, the glass markup, the CSS, and any inline SVG filter. No build step. Add this harness so any state or moment can be pinned:

```html
<script>
  const p = new URLSearchParams(location.search);
  const state = p.get("state");                        // ?state=hover
  if (state) document.documentElement.dataset.state = state;
  const t = p.get("t");                                // ?t=2 freezes animations at 2s
  if (t !== null) {
    document.getAnimations().forEach(a => { a.currentTime = parseFloat(t) * 1000; a.pause(); });
    const svg = document.querySelector("svg");
    svg?.pauseAnimations?.(); svg?.setCurrentTime?.(parseFloat(t));
  }
  window.__ready = true;
</script>
```

Drive forced states from CSS: `:root[data-state="hover"] .glass { /* hover values */ }`.

Then use the bundled scripts (see `scripts/README.md`):

```bash
$SKILL_DIR/scripts/seek-shot.sh glass.html 0 1.5 3        # frame-<t>.png per moment
$SKILL_DIR/scripts/contact-sheet.sh sheet.png frame-*.png  # tile for one-glance review
```

## Quick reference

| Need | Approach |
|---|---|
| Base frost | `backdrop-filter: blur(16px) saturate(160%)` + alpha background |
| Edge of glass | brighter border + masked `::before` lit-corner ring |
| Float and depth | drop shadow + inset top highlight and bottom shade |
| Kill banding | inline `feTurbulence` noise `::after`, opacity ≤ 0.06 |
| Hover | transition transform / shadow / background; small blur delta |
| Entrance (overlays) | `@starting-style { backdrop-filter: blur(0); opacity: 0 }` |
| Liquid refraction | `feDisplacementMap` from animated `feTurbulence`, via `filter`, one element |
| Specular sweep | skewed glint moved with `transform`, on hover or once |
| Safari | always pair `-webkit-backdrop-filter` |
| Reduced transparency | solid surface token, no grain |
| No backdrop-filter support | `@supports not (...)` near-opaque fallback |
