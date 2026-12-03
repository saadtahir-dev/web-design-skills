# Plugins and utils (scroll-page subset)

All plugins are free via `npm install gsap`. Register before use:

```js
gsap.registerPlugin(ScrollToPlugin, SplitText, Flip, Observer, CustomEase);
```

ScrollTrigger has its own file (`scrolltrigger.md`). Deep performance → `web-motion-performance`.

## ScrollToPlugin

Animate scroll position without ScrollTrigger:

```js
gsap.to(window, { duration: 1, scrollTo: { y: "#section", offsetY: 50 } });
gsap.to(scrollContainer, { duration: 1, scrollTo: { x: "max" } });
```

Gate smooth programmatic scroll behind `prefers-reduced-motion: no-preference` (instant jump when reduced).

## ScrollSmoother

GSAP's smooth-scroll wrapper (needs ScrollTrigger + `#smooth-wrapper` / `#smooth-content` structure). Prefer **native scroll** first; treat ScrollSmoother like Lenis (cinematic opt-in). See `smooth-scroll.md`.

## SplitText

```js
const split = SplitText.create(".heading", {
  type: "lines, words",
  linesClass: "line",
  autoSplit: true,
  aria: "auto",
  onSplit(self) {
    return gsap.from(self.lines, {
      yPercent: 100,
      autoAlpha: 0,
      stagger: 0.08,
      duration: 0.7,
      ease: "power4.out",
    });
  },
});
// split.revert() on teardown, or let gsap.context revert
```

Tips: overflow-hidden / `mask: "lines"` for mask reveals; wait for `document.fonts.ready` or use `autoSplit`; avoid chars-only unless necessary; `font-kerning: none` if char splits shift kerning; no SVG `<text>`.

## Flip

```js
const state = Flip.getState(".item");
container.classList.toggle("grid");
Flip.from(state, {
  duration: 0.6,
  ease: "power2.inOut",
  stagger: 0.05,
  absolute: true,
});
```

Useful for grid↔list and expanding cards on a scroll page's interactive sections.

## Observer

Normalize pointer / wheel / touch without tying to scroll position:

```js
Observer.create({
  target: "#area",
  onUp: () => {},
  onDown: () => {},
  tolerance: 10,
  type: "wheel,touch,pointer",
});
```

## Draggable + Inertia

```js
Draggable.create(".box", { type: "x,y", bounds: "#container", inertia: true });
```

Gate to fine pointers; disable under reduced motion when motion is decorative.

## Text / SVG (when the page needs them)

| Plugin | Use |
|---|---|
| ScrambleText | Glitch/scramble reveal (brand-appropriate only) |
| DrawSVG | Stroke draw (`drawSVG: "0% 100%"`); needs visible stroke |
| MorphSVG | Morph path `d`; `shapeIndex` / `type: "rotational"` when linear kinks |
| MotionPath | Move along SVG path; `autoRotate` optional |
| CustomEase / EasePack / CustomWiggle / CustomBounce | Custom curves; still no elastic/bounce as UI defaults |
| Physics2D / PhysicsProps | Decorative physics; not for core scroll story |
| GSDevTools | Dev only; do not ship |
| PixiPlugin | PixiJS display objects |

## gsap.utils

No registration. Omit the value argument to get a reusable function (except `random`, which takes `true` as last arg).

| Helper | Role |
|---|---|
| `clamp(min, max, v?)` | Constrain |
| `mapRange(inMin, inMax, outMin, outMax, v?)` | Remap (scroll → degrees, etc.) |
| `normalize(min, max, v?)` | To 0–1 |
| `interpolate(a, b, p?)` | Lerp numbers/colors/objects |
| `random(min, max[, snap, true])` / `random(array[, true])` | Random; string form in vars: `"random(-100,100)"` |
| `snap(snapTo, v?)` | Grid / allowed values |
| `shuffle(array)` | New shuffled array |
| `distribute({ base, amount\|each, from, grid, ease })` | Spread values across targets |
| `getUnit` / `unitize` | Units |
| `splitColor` | RGB or HSL arrays |
| `selector(scope)` | Scoped query → array |
| `toArray(value, scope?)` | Coerce to array |
| `pipe(f1, f2, …)` | Compose |
| `wrap` / `wrapYoyo` | Cyclic ranges |

Example progress map:

```js
const toDeg = gsap.utils.mapRange(0, 1, 0, 360);
ScrollTrigger.create({
  trigger: ".el",
  start: "top top",
  end: "+=500",
  onUpdate: (self) => gsap.set(".dial", { rotation: toDeg(self.progress) }),
});
```

Still no `window` scroll listener: drive from ScrollTrigger callbacks or CSS `--sc-p` from the craft engine.

## Best practices

- Register every plugin once at app entry
- Revert SplitText / Flip / contexts on unmount
- Do not ship GSDevTools
