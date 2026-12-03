# Lottie / dotLottie

From `lottie-animation` (iart-ai). Bridge from After Effects to product. Prefer **dotLottie** (`.lottie` zip) for new work; `lottie-web` for legacy JSON + SVG renderer needs.

**[added]** Do not recreate the deleted `lottie-animations` duplicate skill; this file is the single Lottie reference.

## Formats

| Format | Notes |
|---|---|
| `.json` | Raw Bodymovin; larger |
| `.lottie` | Zipped; often 60–80% smaller; themes/multi-anim; preferred |

## Web: dotLottie

```bash
npm i @lottiefiles/dotlottie-web
npm i @lottiefiles/dotlottie-react   # React wrapper
```

```js
import { DotLottie } from "@lottiefiles/dotlottie-web";

const dl = new DotLottie({
  canvas: document.querySelector("#lottie"),
  src: "/hero.lottie",
  loop: true,
  autoplay: true,
  renderConfig: { autoResize: true, devicePixelRatio: window.devicePixelRatio },
});
// after load: totalFrames, duration
dl.addEventListener("load", () => {});
dl.addEventListener("complete", () => {});
// cleanup
dl.destroy();
```

Playback: `play` / `pause` / `stop` / `setSpeed` / `setMode("forward"|"reverse"|"bounce")` / `setFrame` / `setSegment(start, end)`. Multi-anim: `loadAnimation(id)` after reading `manifest.animations`.

React: `<DotLottieReact src="..." loop autoplay dotLottieRefCallback={setDl} />`.

## Segments / state

Loop a loading range, then jump to success on `complete`. Or embed state machines in `.lottie` and `stateMachineLoad` / `stateMachineStart`.

## Interactivity

`@lottiefiles/lottie-interactivity`: modes `scroll`, `cursor`, `hover`, `click`, `chain`. Prefer this or IntersectionObserver over raw window scroll.

**[merged]** Manual scroll→frame mapping must not use `window.addEventListener("scroll", ...)`. Use ScrollTrigger, CSS scroll timelines, or a library mode that observes visibility. Pause offscreen (`IntersectionObserver` → `freeze` / `unfreeze`).

## Theming

- Embedded themes: `setTheme("dark")` (preferred).
- Manual JSON color walk (`c.k` 0–1 RGBA): brittle; last resort.

## Mobile parity

`lottie-ios`, `lottie-android`, `lottie-react-native`: same segment/progress concepts.

## Optimization

Ship `.lottie`; lazy-load; canvas/WASM for many simultaneous; keep AE comps lean; recolor via themes.

## Reduced motion

Do not autoplay decorative loops. Show a static frame or a user-triggered play control.

## AE → Bodymovin checklist

1. Sensible size/fps; trim work area.
2. Clear layer names; compress / `.lottie` output.
3. Bake expressions to keyframes.
4. Avoid unsupported: most AE effects, 3D cameras, audio, adjustment layers, heavy layer styles.
5. Flatten rasters where possible; verify on every target runtime.

## Seek / verify (demos)

`autoplay: false` + `?t=N` → `setFrame(N)` for deterministic screenshots.
