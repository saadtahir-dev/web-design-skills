# Choose a 3D approach

## 1. Prefer not to

| Need | Prefer instead |
|---|---|
| Depth on a card | CSS `transform: perspective` + hover tilt, or Vanilla-Tilt |
| Hero atmosphere | Gradient / video / Lottie before Vanta/Three |
| Designer-owned interactive product | Spline |
| Full control, custom shaders, glTF pipeline | Three.js |
| React JSX scene graph | **Out of scope** (R3F not included) |

## 2. Picker

| Job | Tool | Notes |
|---|---|---|
| Flat vector pseudo-3D illustration | Zdog | ~28kb; canvas/SVG |
| Animated WebGL/p5 background | Vanta.js | Needs Three or p5; one instance |
| Pointer/gyro card tilt | Vanilla-Tilt | ~8.5kb; no deps |
| Product viewer, custom scene, instancing | Three.js | Code-first |
| Visual editor → web embed | Spline | `@splinetool/react-spline` is React; vanilla runtime exists |

## 3. Stack flags

| Piece | React-only? |
|---|---|
| Zdog / Vanta / Vanilla-Tilt / three.js core | No |
| `@splinetool/react-spline` | Yes (use `/next` in App Router; or vanilla runtime) |
| `@react-three/fiber` | **Out of scope** (deleted) |

## 4. Shared hard rules

- Lazy-load when near viewport; show a poster/placeholder first (`performance.md` §9).
- `prefers-reduced-motion: reduce` → static image or paused first frame; no gyro/parallax.
- Dispose WebGL / Vanta / Spline resources on unmount.
- Do not put WebGL in the LCP path without a lightweight poster and deferred init.
- Neon purple particle heroes are an AI tell unless the brand asks.
