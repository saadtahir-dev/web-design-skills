# Lightweight 3D effects

From `lightweight-3d-effects` (freshtechbro): Zdog, Vanta.js, Vanilla-Tilt.

## Zdog — pseudo-3D illustrations

Declarative shapes, drag-rotate, canvas or SVG. Keep under ~100 shapes for 60fps.

```js
const illo = new Zdog.Illustration({
  element: '.zdog-canvas',
  zoom: 4,
  dragRotate: true,
  onDragStart() { isSpinning = false; },
});

new Zdog.Ellipse({ addTo: illo, diameter: 20, translate: { z: 10 }, stroke: 5, color: '#636' });
new Zdog.Rect({ addTo: illo, width: 20, height: 20, translate: { z: -10 }, stroke: 3, color: '#E62', fill: true });

function animate() {
  if (isSpinning) illo.rotate.y += 0.03;
  illo.updateRenderGraph();
  requestAnimationFrame(animate);
}
animate();
```

Shapes: `Ellipse`, `Rect`, `RoundedRect`, `Polygon`, `Shape` (lines/beziers), `Cone`, `Cylinder`, `Hemisphere`, `Box` (see upstream). Groups: `Zdog.Group` for hierarchical transforms.

Always call `updateRenderGraph()` after changes. Canvas needs explicit width/height. Prefer canvas for animation, SVG for static.

**Reduced motion:** stop auto-spin; leave drag optional or disable.

## Vanta.js — animated backgrounds

WebGL (Three) or p5 effects: WAVES, CLOUDS, NET, FOG, GLOBE, DOTS, HALO, RINGS, … BIRDS/CELLS need p5.

```js
const effect = VANTA.WAVES({
  el: '#hero',
  mouseControls: true,
  touchControls: true,
  color: 0x23153c, // hex NUMBER, not "#…"
  shininess: 30,
  waveHeight: 15,
  waveSpeed: 0.75,
  zoom: 0.65,
});
// SPA cleanup:
effect.destroy();
```

React: init in `useEffect`, pass `THREE`, destroy on cleanup.

**[merged]** One Vanta instance per page. Mobile / reduced-motion → CSS gradient or still. Lazy-init with IntersectionObserver. Do not force-animate when hidden.

## Vanilla-Tilt — card parallax

```js
VanillaTilt.init(el, {
  max: 12,
  speed: 400,
  glare: true,
  'max-glare': 0.35,
  scale: 1.03, // [merged] keep ≤ 1.05
  gyroscope: true,
});
// cleanup: el.vanillaTilt.destroy();
```

Layered depth: `transform-style: preserve-3d` + children `translateZ(...)`.

**[merged]** Gate with `@media (hover: hover) and (pointer: fine)`. Disable under reduced motion. Prefer modest `max` (8–15°) for UI cards.

## Combined pattern

Vanta (or CSS) behind content; tilt on a few product cards only. Never emoji-led service grids as the design system (`web-design` copy/visual rules).
