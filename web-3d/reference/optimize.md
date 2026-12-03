# 3D performance checklist

Expands `web-design-references/reference/performance.md` **Section 9** (summary: lazy-load near viewport, placeholder first, low-poly start, KTX2/Basis textures, instancing, LOD, low draw calls). Details below from `threejs-webgl` `optimization_checklist.md` + lightweight skill notes.

## Page-level (always)

- [ ] Poster / static image first; init WebGL when near viewport (`IntersectionObserver`).
- [ ] One heavy effect max (one Vanta **or** one Three canvas **or** one Spline).
- [ ] `prefers-reduced-motion`: static fallback; pause rAF when `document.hidden`.
- [ ] Mobile: lower pixel ratio (1), fewer lights/particles, optional scene swap.
- [ ] Measure LCP/INP/CLS; 3D must not own LCP without a lightweight poster.

## Three.js quick wins

- [ ] Reuse geometries and materials; `InstancedMesh` when count > ~50 identical.
- [ ] `renderer.setPixelRatio(Math.min(devicePixelRatio, 2))`.
- [ ] Power-of-two textures; compress (JPEG/WebP/KTX2); color space correct.
- [ ] Limit shadow-casting lights (≤ 2–3); smaller shadow maps on mobile; tight frustum.
- [ ] LOD for complex models; Draco glTF.
- [ ] Merge static geometries / atlases to cut draw calls.
- [ ] `matrixAutoUpdate = false` for fully static meshes after `updateMatrix()`.
- [ ] Dispose geometry/material/texture/renderer on teardown.
- [ ] Prefer render-on-demand when the scene is idle (OrbitControls `change` → render).

## Targets (from source checklist)

| | Desktop | Mobile |
|---|---|---|
| FPS | 60 | 30–60 |
| Draw calls | < 100 | < 50 |
| Visible tris | < 1M | < 100k |
| Pixel ratio | 1–2 | 1 |

Profile with `renderer.info`, Stats.js, Spector.js. Optimize measured bottlenecks only.

## Vanta / Tilt / Zdog

- Vanta: destroy on unmount; reduce `points` / `quantity`; no multi-instance.
- Tilt: visible cards only; destroy on unmount.
- Zdog: < ~100 shapes; skip `updateRenderGraph` when static.

## Spline

- `renderOnDemand={true}` (default).
- Separate mobile scene or zoom-out; fewer lights/polys in editor.
- Lazy `React.lazy` / dynamic import; prefetch only critical scenes.
