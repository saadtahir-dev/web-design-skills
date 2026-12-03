# ASCII animation

From `ascii-animation` (iart-ai). Motion as text characters for terminal intros, retro fields, image/video→ASCII, or Three.js `AsciiEffect`.

**[added]** Included by brief (was unranked); kept as a distinctive lightweight technique.

## Brightness ramp

Map luminance 0..1 → character. Dark→light short ramp: ` .:-=+*#%@`.

70-level Paul Bourke (often listed light→dark; reverse or invert index for dark-on-light).

```js
const lum = (0.2126 * r + 0.7152 * g + 0.0722 * b) / 255;
const ch = ramp[Math.round(lum * (ramp.length - 1))];
```

## Cell aspect (gotcha #1)

Monospace cells are ~2× taller than wide. For `cols` wide:

```js
rows = Math.round(cols * (imgH / imgW) * 0.5);
```

Measure with canvas `measureText('M')` when fonts differ.

## Web render

| Target | When |
|---|---|
| `<pre>` + `textContent` | Generative fields, ~120×60 @ 30fps |
| Canvas `fillText` | Per-char color, larger grids, 60fps |

```css
pre { font-family: ui-monospace, monospace; line-height: 1; letter-spacing: 0; white-space: pre; margin: 0; }
```

Drive frames from injectable time (not raw `Date.now`) so `?t=N` freezes a deterministic frame.

## Image / video

Draw source to offscreen canvas at `cols×rows`, `getImageData` once per frame, map pixels. Video: `<video>` → same path each rAF.

Node helper (needs `sharp`):

```bash
node scripts/img-to-ascii.mjs photo.png --cols 120 [--invert] [--ramp " .:-=+*#%@"]
```

## Three.js AsciiEffect

```js
import { AsciiEffect } from 'three/addons/effects/AsciiEffect.js';
const effect = new AsciiEffect(renderer, ' .:-=+*#%@', { invert: true, resolution: 0.2 });
document.body.appendChild(effect.domElement); // not renderer.domElement
// loop: effect.render(scene, camera);
```

## Terminal

ANSI: hide cursor `?25l`, home `H` each frame (cheaper than full clear), 12–24 fps, restore on SIGINT. Truecolor: `\x1b[38;2;R;G;Bm`.

## Reduced motion

Stop rAF / interval; show one static frame. Decorative ASCII is never required for comprehension.
