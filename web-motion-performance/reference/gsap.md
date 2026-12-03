# GSAP performance

Merged from `gsap-performance` (greensock/gsap-skills, MIT). Aligned with `compositor.md`, `reduced-motion.md`, and `web-motion-scroll` scroll decisions. Changes marked **[merged]** / **[added]**.

Apply when optimizing GSAP for 60fps, reducing layout/paint cost, or cleaning up timelines and ScrollTriggers. Build transforms with `web-motion-scroll` / gsap-core patterns; this file is the performance layer only.

## 1. Prefer transform and opacity

Animating GSAP **x**, **y**, **scaleX**, **scaleY**, **rotation**, **rotationX**, **rotationY**, **skewX**, **skewY**, and **opacity** / **autoAlpha** stays on the compositor. Avoid layout-heavy props when a transform can achieve the same look.

- Prefer: **x**, **y**, **scale**, **rotation**, **opacity** / **autoAlpha**.
- Avoid when possible: **width**, **height**, **top**, **left**, **margin**, **padding**.

GSAP **x** / **y** use transforms (translate) by default — use them instead of **left** / **top**.

On busy pages, prefer a full `transform` string over many Motion-style shorthand layers when profiling shows cost (`web-motion-ui` I14).

## 2. will-change and force3D

Use CSS `will-change: transform` only on elements that will animate (`compositor.md` Section 7). Do not set **will-change** or **force3D** on every element "just in case".

## 3. Batch reads and writes

GSAP batches updates internally. When mixing GSAP with direct DOM reads/writes or layout-dependent code, do all reads first, then all writes (or let GSAP handle the writes). Interleaving causes thrashing (`compositor.md` Section 6).

## 4. Many elements (stagger, lists)

- Use **stagger** instead of many separate tweens with manual delays when the animation is the same.
- For long lists, virtualize or animate only visible items; avoid hundreds of simultaneous tweens.
- Reuse timelines; do not create new timelines every frame.

## 5. Frequently updated properties: quickTo

Prefer **gsap.quickTo()** for properties updated often (mouse followers, pointer tracking). It reuses one tween instead of allocating on every event.

```js
const xTo = gsap.quickTo("#id", "x", { duration: 0.4, ease: "power3" });
const yTo = gsap.quickTo("#id", "y", { duration: 0.4, ease: "power3" });

document.querySelector("#container").addEventListener("pointermove", (e) => {
  xTo(e.clientX);
  yTo(e.clientY);
});
```

**[merged]** Gate decorative pointer followers behind `prefers-reduced-motion: no-preference` and fine-pointer media; under reduce, do not instantiate (`reduced-motion.md` Tier 1). Prefer `pointermove` over `mousemove` when both work.

## 6. ScrollTrigger hygiene **[merged]**

Construction lives in `web-motion-scroll`. Performance rules here:

- **pin: true** promotes the pinned element — pin only what is needed; pin with `start: "top top"` on the wrapper pattern already decided.
- **scrub** with a small number (e.g. `scrub: 1`) can smooth work during scroll; test on low-end devices.
- Call **ScrollTrigger.refresh()** only when layout actually changes (content load, font swap), debounced — not on every resize tick.
- Never drive scroll animation with `window` scroll listeners; ScrollTrigger owns the observation.
- Under reduced motion: use `gsap.matchMedia()` so pins/scrubs/parallax revert and Tier 2 fades remain (`reduced-motion.md`).

## 7. Reduce simultaneous work

- Pause or kill off-screen / inactive animations when the user navigates away or the element leaves view.
- Avoid animating huge numbers of properties on many elements at once; simplify or sequence.
- Clean up on unmount: `tween.kill()`, `timeline.kill()`, `ScrollTrigger.getAll()` scoped kill, or `mm.revert()` for matchMedia setups. Stray tweens keep running and hurt FPS and correctness.

## 8. Do / Don't

| Do | Don't |
|---|---|
| Animate transform + opacity | Animate width/height/top/left for movement when x/y/scale work |
| `will-change` only on active targets | Blanket `force3D` / `will-change` |
| `stagger` for identical multi-item motion | Hundreds of overlapping tweens untested on low-end |
| `quickTo` for high-frequency updates | New tween per `pointermove` |
| Debounced `ScrollTrigger.refresh()` on real layout change | Refresh every resize frame |
| Kill / `mm.revert()` on teardown | Leave ScrollTriggers alive across SPA routes |
