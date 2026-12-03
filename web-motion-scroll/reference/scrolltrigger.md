# ScrollTrigger

Register once before use:

```js
import gsap from "gsap";
import { ScrollTrigger } from "gsap/ScrollTrigger";
gsap.registerPlugin(ScrollTrigger);
```

## Config essentials

| Property | Notes |
|---|---|
| `trigger` | Element whose position defines start (required, or shorthand string) |
| `start` / `end` | `"triggerPos viewportPos"`, pixels, `"+=300"`, `"max"`, or function. Wrap in `clamp()` (v3.12+) |
| `endTrigger` | Different element for end |
| `scrub` | `true` = 1:1; number = catch-up seconds. Do **not** combine with `toggleActions` (scrub wins) |
| `toggleActions` | `"onEnter onLeave onEnterBack onLeaveBack"` — play/pause/resume/reset/restart/complete/reverse/none |
| `pin` | `true` = pin trigger. Animate **children**, not the pinned node |
| `pinSpacing` | default `true`; `false` only when overlaying |
| `horizontal` | horizontal scroller |
| `scroller` | scroll container (default viewport) |
| `markers` | dev only; remove in production |
| `once` | kill trigger after first complete |
| `snap` | number / array / `"labels"` / object |
| `containerAnimation` | for nested triggers inside fake-horizontal tween |
| `refreshPriority` | lower refreshes first; use when creation order ≠ page order |
| Callbacks | `onEnter`, `onLeave`, `onEnterBack`, `onLeaveBack`, `onUpdate`, `onToggle`, `onRefresh`, `onScrubComplete` |

Standalone: `ScrollTrigger.create({ ... })`.

## Pinning **[merged]**

For pinned sections (sticky stack, horizontal pan, scrubbed story):

```js
scrollTrigger: {
  trigger: ".section",
  start: "top top",   // required pin pattern under web-design
  end: "+=1000",
  pin: true,
  scrub: 1,
  anticipatePin: 1,
}
```

- Pin the **wrapper**; scrub / animate the inner track or children
- Set scroll length to the travel distance (`end` function or `"+=N"`)
- Clean up on unmount; disable under reduced motion (see `core.md` matchMedia)
- If a transformed / `overflow:hidden` ancestor breaks pin, pin higher or use `pinReparent: true`

## Scrub

```js
gsap.to(".box", {
  x: 500,
  ease: "none", // required for scrubbed spatial motion
  scrollTrigger: {
    trigger: ".box",
    start: "top center",
    end: "bottom center",
    scrub: 1,
  },
});
```

## Timeline + ScrollTrigger

```js
const tl = gsap.timeline({
  scrollTrigger: {
    trigger: ".story",
    start: "top top",
    end: "+=3000",
    pin: true,
    scrub: 1,
    anticipatePin: 1,
  },
});
tl.from(".step-1", { autoAlpha: 0, y: 40 })
  .from(".step-2", { autoAlpha: 0, y: 40 })
  .to(".bg", { scale: 1.15, ease: "none" }, 0);
```

Put ScrollTrigger on the **timeline**, never on nested child tweens.

## Horizontal scroll (fake horizontal)

```js
const track = document.querySelector(".track");
const scrollTween = gsap.to(track, {
  x: () => -(track.scrollWidth - window.innerWidth),
  ease: "none", // REQUIRED
  scrollTrigger: {
    trigger: ".h-wrap",
    pin: true,
    scrub: 1,
    start: "top top",
    end: () => "+=" + (track.scrollWidth - window.innerWidth),
    invalidateOnRefresh: true,
  },
});

// Nested trigger inside the horizontal move:
gsap.from(".panel-2 .title", {
  autoAlpha: 0,
  y: 40,
  scrollTrigger: {
    trigger: ".panel-2 .title",
    containerAnimation: scrollTween,
    start: "left center",
  },
});
```

Caveats: pinning/snapping unavailable on `containerAnimation` triggers; animate a child, not the pinned element horizontally.

## Snap

```js
snap: {
  snapTo: 1 / 4,
  duration: { min: 0.2, max: 0.6 },
  delay: 0.05,
  ease: "power1.inOut",
}
// or snap: "labels" / "labelsDirectional" on a labeled timeline
```

## Batch reveals

Prefer `ScrollTrigger.batch` over one trigger per card:

```js
ScrollTrigger.batch(".card", {
  start: "top 85%",
  interval: 0.1,
  batchMax: 4,
  onEnter: (els) =>
    gsap.to(els, { autoAlpha: 1, y: 0, stagger: 0.12, overwrite: true }),
  onLeaveBack: (els) =>
    gsap.set(els, { autoAlpha: 0, y: 24, overwrite: true }),
});
```

**[merged]** Content must remain **visible by default** without JS (progressive enhancement). Prefer CSS that shows content, then enhance; or ensure a `noscript` / non-JS stylesheet leaves copy readable. Do not ship a page that is blank until ScrollTrigger runs. Uniform whole-page fade-up (`y: 50` on every section) is a `web-design` tell; use once for a marketing group, or prefer clip-path / craft devices.

Batched callbacks receive `(targets, scrollTriggers)`, unlike normal callbacks.

## Parallax layers

```js
gsap.utils.toArray(".parallax").forEach((layer) => {
  const depth = Number(layer.dataset.depth || 0.3);
  gsap.to(layer, {
    yPercent: -depth * 100,
    ease: "none",
    scrollTrigger: {
      trigger: layer.parentElement,
      scrub: true,
      start: "top bottom",
      end: "bottom top",
    },
  });
});
```

Keep travel subtle; do not parallax body copy. Reduced motion: skip or set depth 0.

## Refresh and cleanup

- `ScrollTrigger.refresh()` after fonts, images, dynamic DOM, accordion open
- Resize auto-refreshes (debounced ~200ms)
- Create triggers top-to-bottom, or set `refreshPriority`
- Kill on teardown:

```js
const ctx = gsap.context(() => {
  /* all gsap + ScrollTrigger here */
}, rootEl);
// on route leave / unmount:
ctx.revert();
// nuclear: ScrollTrigger.getAll().forEach((t) => t.kill());
```

Framework-agnostic cleanup only in this skill (no `gsap-react` recreation). If a React project already uses `@gsap/react` `useGSAP`, that is fine; the pattern above is the portable equivalent.

## scrollerProxy (third-party smooth scroll)

When a library scrolls an inner element (Locomotive), map getters/setters via `ScrollTrigger.scrollerProxy`. Lenis usually scrolls the document and does **not** need a proxy. Full wiring: `smooth-scroll.md`.

After proxy setup, call `ScrollTrigger.update` from the library's scroll event.

## Debugging checklist

| Symptom | Likely cause |
|---|---|
| Wrong fire position | Created before images/fonts; call `refresh()` |
| Pin jumps top-left | Transformed / overflow ancestor; pin higher |
| Plays once, never resets | `toggleActions` / need `scrub` |
| Horizontal not responsive | Function-based `x`/`end` + `invalidateOnRefresh` |
| Markers misaligned | Orphaned triggers; cleanup |
| Nested ST ignored | ScrollTrigger on child inside a parent timeline |

## Do not

- Put ScrollTrigger on tweens nested inside a parent timeline
- Use scrub + toggleActions together
- Use non-`"none"` ease on containerAnimation / scrubbed spatial tracks
- Leave `markers: true` in production
- Use `window.addEventListener("scroll", …)` or `window.scrollY` into framework state for animation progress (`web-design` ban)
- Forget cleanup on SPA navigations
