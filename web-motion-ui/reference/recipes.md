# Animation recipes

Ready-to-build implementations. Start from the recipe, then adapt. Curves are the `--ease-out`, `--ease-in-out`, and `--ease-drawer` tokens from `decision.md`.

Merged from `animate/RECIPES.md` and overlapping patterns in `emil-design-eng` (emilkowalski/skills, MIT). CSS enter/exit notes also from `micro-interaction` (iart-ai/web-animation-skills, MIT). Changes marked **[merged]**.

Every recipe assumes a `prefers-reduced-motion` alternative ships alongside (opacity/color only). Gate `:hover` transforms behind `@media (hover: hover) and (pointer: fine)`.

---

## Button press

```css
.button {
  transition: transform 160ms var(--ease-out);
}

.button:active {
  transform: scale(0.97);
}
```

`scale()` scales children too (label and icons), which is what makes a press feel physical. No hover gating needed for `:active`. Keep scale in 0.95–0.98.

---

## Dropdown, popover, menu, select

```css
.popover {
  transform-origin: var(--transform-origin); /* Base UI supplies this */
  transition:
    opacity 200ms var(--ease-out),
    transform 200ms var(--ease-out);
}

.popover[data-starting-style],
.popover[data-ending-style] {
  opacity: 0;
  transform: scale(0.95);
}
```

The panel should look like it came out of the trigger.

---

## Tooltip

```css
.tooltip {
  transform-origin: var(--transform-origin);
  transition:
    transform 125ms var(--ease-out),
    opacity 125ms var(--ease-out);
}

.tooltip[data-starting-style],
.tooltip[data-ending-style] {
  opacity: 0;
  transform: scale(0.97);
}

.tooltip[data-instant] {
  transition-duration: 0ms;
}
```

Initial delay prevents accidental activation. After the first tooltip is open, neighbours open instantly (skip delay and animation).

---

## Modal

```css
.modal {
  transform-origin: center; /* exempt — not trigger-anchored */
  transition:
    opacity 250ms var(--ease-out),
    transform 250ms var(--ease-out);
}

.modal[data-starting-style],
.modal[data-ending-style] {
  opacity: 0;
  transform: scale(0.96);
}

.backdrop {
  transition: opacity 250ms var(--ease-out);
}
```

Animate backdrop opacity with the modal so they read as one surface. Trap focus; close on Escape.

---

## Drawer / sheet

```css
.drawer {
  transform: translateY(0);
  transition: transform 500ms var(--ease-drawer);
}

.drawer[data-closed] {
  transform: translateY(100%); /* percentage = own height */
}
```

Add drag and it becomes a gesture problem; see **Drag to dismiss** and `gestures.md`.

---

## Toast

```css
.toast {
  opacity: 1;
  transform: translateY(0);
  transition:
    opacity 400ms ease,
    transform 400ms ease;

  @starting-style {
    opacity: 0;
    transform: translateY(100%);
  }
}
```

- Slightly slower and `ease` rather than `--ease-out` can fit a toast's personality (Sonner). Stay cohesive with the product.
- If `@starting-style` isn't available, fall back to a mount flag (`data-mounted` set after first paint).
- Exit the same edge it entered. For stacks in React, prefer `AnimatePresence mode="popLayout"` + `layout` so siblings reflow (see `catalog.md`).

---

## Accordion / collapse **[merged]**

```css
.content {
  overflow: hidden;
  transition:
    height 200ms var(--ease-out),
    opacity 200ms var(--ease-out);
}
```

One of the few places measured `height` is tolerated. Keep it short. Prefer measuring in JS or a headless primitive; or modern CSS:

```css
:root { interpolate-size: allow-keywords; } /* progressive */
.panel { height: 0; overflow: hidden; transition: height 0.3s var(--ease-out); }
.panel[data-open] { height: auto; }
```

Fallback without `interpolate-size`: animate `grid-template-rows: 0fr → 1fr` on a wrapper.

---

## Stagger a group entrance

For a list or grid the user sees occasionally, not one they scroll past all day. Cap total stagger; 30–80ms between items.

```css
.item {
  opacity: 0;
  transform: translateY(8px);
  animation: fadeIn 300ms var(--ease-out) forwards;
}

.item:nth-child(2) { animation-delay: 50ms; }
.item:nth-child(3) { animation-delay: 100ms; }
.item:nth-child(4) { animation-delay: 150ms; }

@keyframes fadeIn {
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
```

Or CSS custom properties: `animation-delay: calc(var(--i, 0) * 50ms)`. Stagger is decorative; never block interaction. Content must remain reachable if the animation never fires (`web-design` reveal rule).

---

## Hold to confirm

For destructive actions where a plain click is too easy.

```css
.overlay {
  clip-path: inset(0 100% 0 0);
  transition: clip-path 200ms var(--ease-out); /* release: snappy */
}

.button:active .overlay {
  clip-path: inset(0 0 0 0);
  transition: clip-path 2s linear;             /* press: progress = linear */
}

.button:active {
  transform: scale(0.97);
}
```

---

## Tab indicator with a color transition

Duplicate the tab list. Style the copy as the active state. Clip so only the active tab shows; animate the clip:

```css
.tabs-active-copy {
  clip-path: inset(0 60% 0 20%); /* driven by active tab position */
  transition: clip-path 250ms var(--ease-in-out);
}
```

Text and background change together because they are one revealed surface. React alternative: shared `layoutId` underline (see `catalog.md`).

---

## Scroll reveal (marketing only)

Don't apply to functional UI a user visits daily. Prefer clip-path over fade-and-slide-every-section. Fire once.

```css
.reveal {
  clip-path: inset(0 0 100% 0);
  transition: clip-path 600ms var(--ease-in-out);
}

.reveal[data-visible] {
  clip-path: inset(0 0 0 0);
}
```

Trigger with `IntersectionObserver`, or Motion `useInView` with `{ once: true, margin: "-100px" }`. **[merged]** Content must be visible by default if the observer never runs; don't gate readability on the class. Scroll-timeline / pin patterns: `web-motion-scroll`.

---

## Drag to dismiss

Springs, not fixed durations; the user can reverse mid-motion.

```js
const timeTaken = Date.now() - dragStartTime.current;
const velocity = Math.abs(swipeAmount) / timeTaken;

if (Math.abs(swipeAmount) >= SWIPE_THRESHOLD || velocity > 0.11) {
  dismiss();
}

// Set transform on the dragged element directly (not a CSS var on the parent)
element.style.transform = `translateY(${distance}px)`;
```

Checklist: pointer capture; multi-touch guard (`if (isDragging) return`); rubber-band past edges; settle with `{ type: "spring", duration: 0.5, bounce: 0.2 }`. Full physics: `gestures.md`.

---

## Masking a crossfade that won't settle

```css
.content {
  transition:
    filter 200ms ease,
    opacity 200ms ease;
}

.content.transitioning {
  filter: blur(2px);
  opacity: 0.7;
}
```

Keep blur under 20px (Safari cost). Combine with press scale for morphing button labels.

---

## Programmatic without a library (WAAPI)

```js
element.animate(
  [{ clipPath: "inset(0 0 100% 0)" }, { clipPath: "inset(0 0 0 0)" }],
  { duration: 1000, fill: "forwards", easing: "cubic-bezier(0.77, 0, 0.175, 1)" }
);
```

---

## Pure CSS enter / exit (display and popover)

```css
.drawer {
  transition:
    transform 0.25s var(--ease-out),
    opacity 0.25s var(--ease-out),
    display 0.25s allow-discrete;
}
.drawer[hidden] {
  opacity: 0;
  transform: translateX(100%);
  display: none;
}
@starting-style {
  .drawer:not([hidden]) {
    opacity: 0;
    transform: translateX(100%);
  }
}

[popover] {
  opacity: 0;
  transform: scale(0.95);
  transition:
    opacity 0.2s var(--ease-out),
    transform 0.2s var(--ease-out),
    overlay 0.2s allow-discrete,
    display 0.2s allow-discrete;
}
[popover]:popover-open {
  opacity: 1;
  transform: scale(1);
}
@starting-style {
  [popover]:popover-open {
    opacity: 0;
    transform: scale(0.95);
  }
}
```

Baseline in current Chromium / Safari / Firefox; degrade to instant show/hide when unsupported.
