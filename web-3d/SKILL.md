---
name: web-3d
description: Lightweight and full 3D on the web under web-design - Zdog, Vanta.js, Vanilla-Tilt, Three.js (WebGL/WebGPU), and Spline embeds. Use when adding decorative 3D, hero WebGL backgrounds, product viewers, interactive Spline scenes, or optimizing draw calls and textures. Does not cover React Three Fiber, Babylon.js, PlayCanvas, A-Frame or PixiJS. Perf summary lives in web-design-references performance.md section 9.
license: MIT (claudedesignskills). See NOTICE.md.
---

# Web 3D

3D and depth effects for marketing and product pages. Extends `web-design` and points heavy performance detail at `web-design-references` `reference/performance.md` Section 9 (this skill expands the implementation).

**[added]** Do not recreate deleted skills: react-three-fiber, babylonjs, playcanvas, aframe-webxr, pixijs-2d, blender, substance.

## Reference map

| File | Use it for |
|---|---|
| `reference/choose.md` | Lightweight vs Three.js vs Spline; when not to use 3D |
| `reference/lightweight.md` | Zdog, Vanta.js, Vanilla-Tilt |
| `reference/threejs.md` | Scene graph, cameras, lights, loaders, interaction, WebGPU |
| `reference/materials.md` | Material picker and PBR notes |
| `reference/optimize.md` | Checklist; links to `performance.md` §9 |
| `reference/spline.md` | Spline editor export, React/Next embed, events |

## How to use

1. Ask whether CSS depth, a still image, or Lottie covers the need. 3D is expensive for LCP/INP.
2. `choose.md`: prefer lightweight decorative libs; Three.js for code-owned scenes; Spline when designers own the scene.
3. Always: placeholder first, lazy-load near viewport, reduced-motion static fallback, dispose on unmount.
4. Perf targets and monitoring: `web-design-references/reference/performance.md` §9 + this skill's `optimize.md`.

## Precedence

The user's brief → `web-design` → `web-design-references` (performance §9, a11y) → this skill → `web-motion-libraries` / `web-motion-scroll` when wiring Motion/GSAP around a canvas.

Overrides (**[merged]** only where listed):

- **No R3F default.** Vanilla Three.js or Spline React wrapper only.
- **Tilt scale:** ≤ 1.05 on marketing cards; behind fine-pointer hover; disable under reduced motion.
- **Vanta / WebGL backgrounds:** one active effect max; static CSS fallback on mobile / reduced motion.
- **Pixel ratio:** `Math.min(devicePixelRatio, 2)` (1 on low-end mobile).
