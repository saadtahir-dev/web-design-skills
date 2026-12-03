# Smooth scroll sync (Lenis / Locomotive)

**Default: native document scroll.** Smooth-scroll libraries are opt-in for high `MOTION_INTENSITY` cinematic brand pages. Never fight native scroll on content-heavy product/docs pages. Always skip the library under `prefers-reduced-motion`.

Root cause of nearly all Lenis/Locomotive + ScrollTrigger bugs: **two animation loops**. Fix = one loop; update ScrollTrigger on every smoothed scroll tick.

## Prefer order **[merged]**

1. Native scroll + ScrollTrigger (or scroll-craft engine)
2. Lenis (smooths real document; no `scrollerProxy` needed)
3. ScrollSmoother (GSAP-native wrapper)
4. Locomotive Scroll (inner scroller; requires `scrollerProxy` + `scroller:` on every trigger)

## Lenis + ScrollTrigger (canonical)

```js
import Lenis from "lenis";
import gsap from "gsap";
import { ScrollTrigger } from "gsap/ScrollTrigger";

gsap.registerPlugin(ScrollTrigger);

const prefersReduced = matchMedia("(prefers-reduced-motion: reduce)").matches;

let lenis;
let update;
if (!prefersReduced) {
  lenis = new Lenis({ duration: 1.2, smoothWheel: true });
  lenis.on("scroll", ScrollTrigger.update);
  // gsap.ticker time is SECONDS; lenis.raf wants MILLISECONDS
  update = (time) => lenis.raf(time * 1000);
  gsap.ticker.add(update);
  gsap.ticker.lagSmoothing(0);
}
// Define ScrollTriggers normally; they work with or without Lenis

// cleanup
function teardown() {
  if (lenis) {
    gsap.ticker.remove(update);
    lenis.destroy();
  }
  ScrollTrigger.getAll().forEach((t) => t.kill());
}
```

**Do not** also run a standalone `requestAnimationFrame` loop for Lenis. Delete tutorial `function raf(t){ lenis.raf(t); requestAnimationFrame(raf) }` loops.

### Lenis extras

- Nested scrollables (modals, code blocks): `data-lenis-prevent`
- Anchors: route `#hash` clicks through `lenis.scrollTo(id, { offset })` so native jumps do not fight Lenis
- After layout changes: `ScrollTrigger.refresh()` and `lenis.resize()` if needed
- Do **not** set `scrollerProxy` under Lenis (it scrolls the document)

## Locomotive Scroll + ScrollTrigger

Locomotive scrolls an inner `[data-scroll-container]`, so proxy is mandatory:

```js
import LocomotiveScroll from "locomotive-scroll";

const locoScroll = new LocomotiveScroll({
  el: document.querySelector("[data-scroll-container]"),
  smooth: true,
  smartphone: { smooth: false, breakpoint: 768 },
});

locoScroll.on("scroll", ScrollTrigger.update);

ScrollTrigger.scrollerProxy("[data-scroll-container]", {
  scrollTop(value) {
    return arguments.length
      ? locoScroll.scrollTo(value, { duration: 0, disableLerp: true })
      : locoScroll.scroll.instance.scroll.y;
  },
  getBoundingClientRect() {
    return { top: 0, left: 0, width: innerWidth, height: innerHeight };
  },
  pinType: document.querySelector("[data-scroll-container]").style.transform
    ? "transform"
    : "fixed",
});

ScrollTrigger.addEventListener("refresh", () => locoScroll.update());
ScrollTrigger.refresh();
```

Every ScrollTrigger needs `scroller: "[data-scroll-container]"`. Pin with `start: "top top"`.

### Locomotive HTML / attributes (when used)

Required: `data-scroll-container`. Optional sections: `data-scroll-section`. Element attrs: `data-scroll`, `data-scroll-speed`, `data-scroll-sticky`, `data-scroll-call`, `data-scroll-id`, `data-scroll-offset`, `data-scroll-direction`, `data-scroll-target`.

Init options of note: `lerp` (lower = smoother), `multiplier`, `class: "is-inview"`, tablet/smartphone breakpoints.

**Fixed elements:** put `position: fixed` chrome **outside** the scroll container, or use sticky attrs carefully.

**A11y:** `smooth: !prefersReducedMotion`. Destroy on SPA unmount: `locoScroll.destroy()`.

Do not drive animations from raw `locoScroll.on('scroll')` into React/Vue state every tick; use ScrollTrigger scrub / callbacks instead (avoids the banned scroll→framework-state pattern).

## Symptom → cause

| Symptom | Cause |
|---|---|
| Jitter / stutter | Standalone rAF + ticker both driving Lenis |
| Scroll stuck / glacial | Missing `* 1000` on `lenis.raf` |
| Markers drift | `ScrollTrigger.update` not on Lenis/Loco scroll |
| Jitter on heavy frames | Missing `lagSmoothing(0)` |
| Pins jump (Lenis) | Wrongly added `scrollerProxy` |
| Pins jump (Loco) | Wrong `pinType` / missing `scroller:` |
| Anchor jump then snap | Hash not routed via `scrollTo` |
| Worse after each route | No cleanup; loops stack |

## Do not

- Default to Locomotive for new Astro/marketing builds when native or Lenis suffice
- Use `window` scroll listeners for progress
- Keep smooth scroll under reduced motion
- Ship without destroy / ticker remove on navigation
