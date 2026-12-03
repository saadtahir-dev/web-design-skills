# Choose an animation library

## 1. Prefer no library

| Need | Prefer |
|---|---|
| Button / menu / toast / drawer | `web-motion-ui` recipes (CSS / WAAPI) |
| Simple fade / transform | CSS `@keyframes` or WAAPI |
| Scroll timeline / pin / scrub | `web-motion-scroll` (GSAP ScrollTrigger), not anime scroll listeners |
| Perf / reduced-motion tiers | `web-motion-performance` |

Add a library when you need timeline orchestration, SVG morph of mismatched paths, designer-exported vectors (Lottie/Rive), route morphs, or React declarative gestures that CSS cannot express cleanly.

## 2. Picker

| Job | Library | Stack |
|---|---|---|
| SVG draw-on / simple morph / path follow | CSS, SMIL, or anime.js; MorphSVG/Flubber for hard morphs | Any |
| Designed AE timeline (play/pause/segment) | Lottie / dotLottie | Any (+ React wrappers) |
| Interactive state machine vectors | Rive | Any (+ React wrappers) |
| Page / route crossfade or shared element | **View Transitions API** first | Any (Astro native) |
| MPA with AJAX container swap (no framework router) | Barba.js + GSAP | Vanilla / static MPA |
| React UI gestures, layoutId, AnimatePresence | Motion (`motion/react`) | **React only** |
| React physics springs / trails | React Spring | **React only** |
| Timeline choreography, stagger grids, SVG, non-React | anime.js | Any |
| Copy-paste animated marketing components | Magic UI / React Bits | **React only** |
| Retro / terminal / ASCII effect | ASCII (this skill) | Any |
| Scroll-driven marketing pages | `web-motion-scroll` GSAP | Any |

## 3. React-only (do not use outside React)

**[added]** Explicit flags for the Astro-first site and mixed stack:

| Library | React-only? | Notes |
|---|---|---|
| Motion / Framer Motion | Yes (primary API) | Vanilla Motion exists for some APIs; this skill documents the React path |
| React Spring / Popmotion-in-React | Yes | |
| Magic UI | Yes | Tailwind + Motion + shadcn |
| React Bits | Yes | |
| `@lottiefiles/dotlottie-react` | React wrapper | Core `@lottiefiles/dotlottie-web` is framework-agnostic |
| `rive-react` / `@rive-app/react-canvas` | React wrapper | Core Rive runtime is framework-agnostic |
| `@splinetool/react-spline` | React (`web-3d`) | |
| anime.js, Barba, Lottie web, SVG CSS/SMIL | No | |

## 4. Do not mix engines

From `web-design` `taste-rules.md` Section 7: **don't mix animation engines on the same element tree** (e.g. GSAP and Motion fighting transforms). One owner per subtree. A Motion wrapper around a Lottie/Rive canvas is fine if Motion only animates the wrapper (opacity/position), not the same properties the runtime owns.

## 5. Hard rules from web-design (reminder)

- Animate `transform` / `opacity` (and premium materials when smooth). No `top`/`left`/`width`/`height` for motion unless collapse panels (`web-motion-ui` exception).
- Ease-out exponential family for UI tweens. No bounce/elastic CSS easings.
- Reduced motion mandatory.
- No `window` scroll listeners for animation.
- Max one marquee; no perpetual micro-loops on informational content.
- Hover scale caps: UI ≤ 1.03, media ≤ 1.05.
