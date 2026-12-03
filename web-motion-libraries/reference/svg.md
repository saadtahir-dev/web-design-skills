# SVG animation

From `svg-animation` (iart-ai/web-animation-skills). Crisp vector motion for icons, logos, signatures, data marks.

## When

Stroke draw-on, shape morph / icon toggles, motion along a path, animated gradients/filters, animated logos.

## 1. Stroke draw-on

Set dash = path length, offset = length (invisible), animate offset to 0.

```css
.path {
  stroke-dasharray: var(--len);
  stroke-dashoffset: var(--len);
  animation: draw 1.4s cubic-bezier(0.16, 1, 0.3, 1) forwards;
}
@keyframes draw { to { stroke-dashoffset: 0; } }
```

**[merged]** Prefer ease-out-expo family over bare `ease` for UI draw-ons.

Measure length:
```js
const len = path.getTotalLength();
path.style.setProperty("--len", String(len + 1)); // pad 1 to avoid end clip
```

No-JS: `pathLength="1"` then `stroke-dasharray: 1; stroke-dashoffset: 1;` animate to 0.

Gotchas: `getTotalLength` ignores CSS transforms (desired). Compound `M` subpaths draw together; split `<path>`s to stagger. Text must be converted to paths. Strokes only (`fill: none`).

**[merged]** Scroll-driven draw-on: do **not** use `document.addEventListener("scroll", ...)`. Drive with CSS `animation-timeline: view()`, IntersectionObserver + rAF, or GSAP ScrollTrigger (`web-motion-scroll`).

## 2. Morphing

Naive `d` morph needs matching command structure. Otherwise:

- **GSAP MorphSVG** (free with modern GSAP; verify current Club/free status if targeting an older pin): handles mismatched counts.
```js
gsap.registerPlugin(MorphSVGPlugin);
MorphSVGPlugin.convertToPath("circle, rect, ellipse, line, polygon");
gsap.to("#start", { morphSVG: "#end", duration: 0.8, ease: "power2.out" });
```
- **Flubber**: `interpolate(a, b)` for framework value plumbing (React Motion values, etc.).

Icon toggles (hamburger ↔ close): prefer transform/opacity on lines, not `d` morph. Use `transform-box: fill-box` + `transform-origin: center`.

## 3. Motion along a path

- GSAP MotionPath: `align`, `autoRotate`, `alignOrigin`.
- CSS: `offset-path: path("...");` + `offset-distance` keyframes; `offset-rotate: auto`.
- SMIL: `<animateMotion>` + `<mpath>` for portable self-contained SVG in evergreen browsers.

## 4. Gradients and filters

Animate `gradientTransform` / stop offsets for sheens. Filters (`feDisplacementMap`, blur) are paint-heavy; prefer transform/opacity when possible.

## 5. Driver choice

| Need | Use |
|---|---|
| Single declarative draw/fade | CSS |
| Self-contained, no JS | SMIL |
| Coordinated / scrubbable / scroll-tied | GSAP (`web-motion-scroll`) |
| Mismatched morph | MorphSVG or Flubber |
| Path follow | GSAP MotionPath or CSS offset-path |

SMIL: fine for icon assets in evergreen; historically deprecation-flagged; skip for scroll-sync.

## 6. Authoring

- Inline SVG in the DOM (not `<img>`) so CSS/JS can reach internals.
- Explicit `viewBox`; drop fixed width/height for fluid scale.
- SVGO: keep `viewBox`, disable `cleanupIds`, `mergePaths`, `convertShapeToPath` when animating; use `prefixIds` when inlining many SVGs.

```js
// svgo.config.js essentials
{ name: "preset-default", params: { overrides: {
  removeViewBox: false, cleanupIds: false, mergePaths: false,
  convertShapeToPath: false, removeHiddenElems: false, inlineStyles: false,
}}}
```

## 7. Reduced motion

```css
@media (prefers-reduced-motion: reduce) {
  .path { animation: none; stroke-dashoffset: 0; }
}
```

Functional icon toggles: keep state change, drop duration. Decorative loops: pause or hide.
