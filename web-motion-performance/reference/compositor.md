# Compositor-only animation

Merged from `60fps-animation` (+ `references/patterns-and-profiling.md`, iart-ai/web-animation-skills, MIT) and shared rules from `gsap-performance` / `web-design` `taste-rules.md` Section 7.A. Changes marked **[merged]** / **[added]**.

The browser paints in stages: **layout → paint → composite**. Animating layout or heavy paint properties every frame blocks the main thread. Animating **`transform`** and **`opacity`** stays on the compositor (often GPU) and is what holds 60/120fps.

## 1. Property cost cheat sheet

| Property | Pipeline stage | Verdict |
|---|---|---|
| `transform` | Composite only | Cheap — animate freely |
| `opacity` | Composite only | Cheap — animate freely |
| `filter` | Paint (+ composite) | Expensive — avoid animating blur radius; prefer opacity cross-fade. **[merged]** Allowed sparingly when smooth (`taste-rules` 7.A premium materials) |
| `clip-path` / `mask` | Paint | Moderate; cheaper than filter; allowed when smooth |
| `box-shadow` | Paint (large area) | Expensive — pseudo + opacity |
| `width`, `height` | Layout + Paint | Avoid — use scale / FLIP / grid rows |
| `top`, `left`, `right`, `bottom` | Layout + Paint | Avoid — use translate |
| `margin`, `padding`, `border-width` | Layout + Paint | Avoid |
| `color`, `background-color` | Paint | Acceptable in moderation (Tier 3) |
| `background-position` | Paint | Prefer translate on a child |

## 2. Map expensive → cheap

| Animating (expensive) | Replace with |
|---|---|
| `width` / `height` | `scaleX()` / `scaleY()` (+ FLIP for true size without stretch) |
| `top` / `left` / `margin` | `translate()` |
| `box-shadow` | Opacity of a pseudo-element that already holds the shadow |
| `filter: blur()` | Cross-fade two layers via `opacity`, or accept sparingly |
| `background-position` | `translate()` on a child layer |

```css
/* BAD: layout every frame */
.box { transition: left 300ms, width 300ms; left: 0; width: 100px; }
.box:hover { left: 200px; width: 200px; }

/* GOOD: compositor-only */
.box {
  transition: transform 300ms var(--ease-out);
  transform: translateX(0) scaleX(1);
  transform-origin: left center;
}
.box:hover { transform: translateX(200px) scaleX(2); }
```

`scaleX` / `scaleY` stretch text and children. When content must stay crisp, use **FLIP**.

Always gate hover motion with `@media (hover: hover) and (pointer: fine)` and respect reduced-motion tiers (`reduced-motion.md`). UI hover scale caps stay ≤ 1.03 (`web-motion-ui`).

## 3. Cheap box-shadow via pseudo opacity

```css
.card { position: relative; }
.card::after {
  content: "";
  position: absolute;
  inset: 0;
  border-radius: inherit;
  box-shadow: 0 12px 28px rgb(0 0 0 / 0.35);
  opacity: 0;
  transition: opacity 300ms var(--ease-out);
  pointer-events: none;
}
.card:hover::after { opacity: 1; }

@media (prefers-reduced-motion: reduce) {
  .card::after { transition: opacity 150ms var(--ease-out); }
}
```

The blur is rasterized once; hover only changes compositor opacity.

## 4. FLIP (First, Last, Invert, Play)

Animate a real layout change (reorder, resize, move between containers) with transform only. Measure First and Last, invert so the element looks unmoved, then play transform back to identity. The DOM ends in the real final layout.

```js
function flip(el, mutate) {
  const first = el.getBoundingClientRect();
  mutate();
  const last = el.getBoundingClientRect();

  const dx = first.left - last.left;
  const dy = first.top - last.top;
  const sx = first.width / last.width;
  const sy = first.height / last.height;

  el.animate(
    [
      {
        transformOrigin: "top left",
        transform: `translate(${dx}px, ${dy}px) scale(${sx}, ${sy})`,
      },
      { transformOrigin: "top left", transform: "none" },
    ],
    { duration: 300, easing: "cubic-bezier(0.23, 1, 0.32, 1)" }
  );
}

flip(card, () => targetContainer.appendChild(card));
```

### Batched FLIP reorder

```js
function flipReorder(container, mutate) {
  const items = [...container.children];
  const firsts = new Map(items.map((el) => [el, el.getBoundingClientRect()]));

  mutate();

  items.forEach((el) => {
    const first = firsts.get(el);
    const last = el.getBoundingClientRect();
    const dx = first.left - last.left;
    const dy = first.top - last.top;
    if (dx || dy) {
      el.animate(
        [{ transform: `translate(${dx}px, ${dy}px)` }, { transform: "none" }],
        { duration: 300, easing: "cubic-bezier(0.23, 1, 0.32, 1)" }
      );
    }
  });
}
```

Under `prefers-reduced-motion: reduce`, skip FLIP and apply the DOM mutation only (Tier 1/2 — no large travel).

## 5. Height: auto and accordions **[merged]**

`height: auto` was not interpolatable historically. Prefer:

```css
/* Cross-browser default: grid track */
.wrapper {
  display: grid;
  grid-template-rows: 0fr;
  transition: grid-template-rows 280ms var(--ease-out);
}
.wrapper.open { grid-template-rows: 1fr; }
.wrapper > .content { overflow: hidden; min-height: 0; }

@media (prefers-reduced-motion: reduce) {
  .wrapper { transition: none; } /* instant open/close — Tier 2 */
}
```

```css
/* Modern where supported (Chromium ~129+): size keywords */
.panel {
  interpolate-size: allow-keywords;
  height: 0;
  overflow: clip;
  transition: height 280ms var(--ease-out);
}
.panel.open { height: auto; }
```

Support note: treat `interpolate-size` / `calc-size()` as progressive enhancement; keep the grid technique as the default. This is the same accordion carve-out as `web-motion-ui` (short duration only; not a license to animate `top`/`left`/`width` casually).

## 6. Avoid layout thrashing

Reading layout (`offsetWidth`, `getBoundingClientRect`, `scrollTop`, `getComputedStyle`) after a write forces synchronous reflow. Interleaving reads and writes in a loop thrashes.

```js
// BAD
items.forEach((el) => {
  const w = el.offsetWidth;
  el.style.width = w * 1.5 + "px";
});

// GOOD: all reads, then all writes
const widths = items.map((el) => el.offsetWidth);
items.forEach((el, i) => {
  el.style.width = widths[i] * 1.5 + "px";
});
```

For frame-synced work, read then write inside one `requestAnimationFrame`. Prefer letting GSAP own writes when using GSAP (`gsap.md`).

## 7. will-change: just in time

`will-change: transform` promotes a layer early and avoids a start hitch. Every promoted layer costs GPU memory.

```css
.menu { will-change: transform; } /* only while about to animate */
```

```js
el.addEventListener("pointerenter", () => { el.style.willChange = "transform"; });
el.addEventListener("transitionend", () => { el.style.willChange = "auto"; });
```

Rules:

- Apply just before animation; remove when idle (`will-change: auto`).
- Never blanket-apply to many elements.
- Never leave it permanently on large or numerous nodes.
- Prefer `will-change` over permanent `translateZ(0)` hacks (harder to undo).
- Do not set `force3D` / `will-change` "just in case" on every GSAP target (`gsap.md`).

## 8. Scroll-linked motion **[merged]**

Do **not** drive parallax or progress with `window.addEventListener('scroll', ...)` or `window.scrollY` into framework state (`taste-rules` Section 7 ban). Use:

- CSS scroll-driven animations (`animation-timeline: view()` / `scroll()`)
- IntersectionObserver for enter/exit
- GSAP ScrollTrigger (`web-motion-scroll`)
- Framework motion-value primitives that do not write React/Vue state every scroll event

## 9. Quick reference

| Goal | Do this |
|---|---|
| Move element | `transform: translate()` |
| Resize without distortion | FLIP with `transform` |
| Shadow on hover | Opacity of shadow pseudo |
| Expand to content height | grid `0fr→1fr`, or `interpolate-size` where supported |
| Many elements moving | Batch rect reads, then writes / animations |
| Smooth animation start | `will-change` JIT, remove when idle |
| Prove compositor-only | DevTools Performance: no per-frame Layout/Paint (`audit.md`) |

## 10. Gotchas

- `transform` percentages are relative to the element's own box, not the parent (unlike `left: %`).
- Overusing `will-change` or `translateZ(0)` creates too many layers and hurts performance.
- `backdrop-filter` only on fixed/sticky chrome (`taste-rules` 7.A); never on large scrolling areas.
- Grid collapse content needs `overflow: hidden` and `min-height: 0`.
- Always pair compositor work with tiered reduced-motion (`reduced-motion.md`).
