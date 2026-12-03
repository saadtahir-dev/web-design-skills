# Spline

From `spline-interactive` (freshtechbro). Browser visual 3D editor → web export. Prefer when designers own the scene; use Three.js when engineering owns meshes/shaders.

**[added]** Do not point agents at deleted Babylon / R3F alternatives listed in the source "Related Skills".

## React embed

```bash
npm i @splinetool/react-spline @splinetool/runtime
```

```jsx
import Spline from '@splinetool/react-spline';

export default function Hero() {
  return (
    <div style={{ width: '100%', height: 600 }}>
      <Spline scene="https://prod.spline.design/YOUR-SCENE-ID/scene.splinecode" />
    </div>
  );
}
```

Next App Router: `import Spline from '@splinetool/react-spline/next'` (or `dynamic(..., { ssr: false })`) to avoid hydration issues.

## Events and control

Props: `onSplineMouseDown`, `onSplineMouseUp`, `onSplineMouseHover`, `onSplineKeyDown` / `Up`, `onSplineStart`, `onSplineScroll`, …

```jsx
function onLoad(app) {
  splineApp.current = app;
  const product = app.findObjectByName('Product');
  // product.position / rotation / scale / material.color.set(0xff6b6b)
}
// later:
splineApp.current.emitEvent('mouseHover', 'Card');
splineApp.current.emitEventReverse('mouseHover', 'Card');
splineApp.current.setZoom(0.7);
```

Store the Application and SPEObjects in refs (survive re-renders). Call `emitEvent` only after load.

## Patterns

- Lazy: `React.lazy(() => import('@splinetool/react-spline'))` + `Suspense` fallback / poster.
- Responsive: separate mobile `.splinecode` or adjust camera/zoom on resize.
- GSAP ScrollTrigger: `onEnter` → `emitEvent` (`web-motion-scroll`); no window scroll listeners for the effect itself.
- Motion: animate the **container** opacity/y; leave the canvas to Spline.
- Export GLB from Spline → `GLTFLoader` in Three when you need code-side control.

## Perf

`renderOnDemand` (default true). Editor: decimate, compress textures, ≤ 2–3 lights, simpler materials, LOD. Prefetch only above-the-fold scenes.

## Reduced motion

Skip autoplay interactions; show a rendered still or first frame; do not auto-emit hover loops.

## Pitfalls

- Relative/invalid scene URL (must be published Spline URL).
- Wrong prop names (`onMouseDown` vs `onSplineMouseDown`).
- Events not configured on the object in the editor.
- Mobile jank from desktop-detail scenes.
- Hydration errors from SSR without the Next entry or `ssr: false`.
