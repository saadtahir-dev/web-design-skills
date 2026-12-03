# Micro-interaction catalog

Curated patterns for small UI feedback. Sources: carry-over `interaction_patterns.md` (freshtechbro/claudedesignskills, MIT) and `micro-interaction` (iart-ai/web-animation-skills, MIT). Filtered against `web-design` and `decision.md`. Dropped or rewritten items are listed in MERGE-LOG.

Prefer recipes in `recipes.md` when they cover the same case. This file adds form/loading/nav patterns and Motion/React notes.

**Global rules for every pattern:** `transform`/`opacity` first; durations 100–250ms for click response; hover behind `@media (hover: hover) and (pointer: fine)`; hover scale ≤ 1.03 (media ≤ 1.05); reduced motion = keep meaning, drop travel; no custom cursors; no `window` scroll listeners; no bounce/elastic CSS easings.

---

## 1. Buttons

### 1.1 Hover lift

```css
@media (hover: hover) and (pointer: fine) {
  .button-lift:hover {
    transform: translateY(-2px);
    box-shadow: 0 4px 12px rgb(0 0 0 / 0.15);
  }
}
.button-lift {
  transition: transform 0.2s var(--ease-out), box-shadow 0.2s ease;
}
.button-lift:active {
  transform: translateY(0) scale(0.97);
}
```

### 1.2 Ripple (optional, not default)

Material-style press confirmation. Prefer the scale press from `recipes.md` unless the brand voice asks for a ripple. Implement with a short-lived child `span` and a `transform`/`opacity` keyframe; clean up the node after the animation. Keep under 600ms. Honor reduced motion (skip the ripple, keep press scale).

### 1.3 Loading → success morph

Keep the button mounted; animate label opacity out and spinner (then check) in. Announce state with `aria-busy` / `aria-live`. Never `scale(0)` for the spinner entrance.

**Dropped:** magnetic button with `elastic.out` (elastic banned; proximity magnets are high-frequency noise on toolbars).

---

## 2. Forms and inputs

### 2.1 Floating label

Standard CSS: label absolutely positioned; on `:focus` or `:not(:placeholder-shown)` move up with `transform`/`font-size` transitions (~200ms ease-out). Prefer a visible `<label>` always associated via `for`/`id`. Don't rely on placeholder alone for the accessible name.

### 2.2 Validation feedback

Animate border-color and an adjacent icon with opacity + small translate (≤ 8px). Always show a text error (`aria-invalid`, `aria-describedby`); icons alone fail a11y. No shake by default; if used for error, keep under 200ms and disable under reduced motion.

### 2.3 Password strength / character count

Progress width or SVG `stroke-dashoffset` via `transform`/`opacity` friendly techniques. Prefer `scaleX` on a progress fill over animating `width` when possible. Text labels for strength, not color alone.

---

## 3. Loading states

### 3.1 Skeleton

Shimmer via `background-position` on a gradient, or opacity pulse. Infinite loops only while loading. Under reduced motion: static placeholder, no shimmer.

### 3.2 Progress bar

```css
.progress-fill {
  transform-origin: left center;
  transform: scaleX(var(--p, 0));
  transition: transform 0.4s var(--ease-out);
}
```

**[merged]** Prefer `scaleX` over animating `width`.

### 3.3 Spinner

`transform: rotate` with `linear` infinite. Faster spin (~0.8s/turn) feels snappier than a slow one at the same load time (`decision.md` perceived performance).

---

## 4. Navigation

### 4.1 Hamburger → X

Animate the three bars with `transform`/`opacity` (rotate ends, fade middle). Name properties; avoid `transition: all`.

### 4.2 Dropdown with stagger

Use `recipes.md` popover origin rules. Optional 30–80ms item stagger on open for occasional menus; skip stagger on high-frequency menus. React: variants + `staggerChildren` (see Section 8).

### 4.3 Active tab indicator

Shared `layoutId` underline, or the clip-path dual-list recipe in `recipes.md`. Spring: critically damped or `stiffness: 300–500, damping: 30–40`.

---

## 5. Hover (media and cards)

### 5.1 Image zoom

```css
.media { overflow: hidden; }
.media img {
  transition: transform 0.3s var(--ease-out);
}
@media (hover: hover) and (pointer: fine) {
  .media:hover img { transform: scale(1.05); } /* media ceiling */
}
```

### 5.2 Card overlay reveal

Overlay opacity + `translateY` on hover (gated). Content underneath must remain operable via keyboard without hover.

**Dropped:** vanilla-tilt / free mouse-tilt as a default card effect (decorative, high-frequency, vestibular risk). Allowed only as a rare marketing flourish with reduced-motion off and hover gating, using a spring-smoothed value (`gestures.md`), not raw mouse binding.

---

## 6. Toggle and switch

CSS knob with `transform: translateX(...)` and 200–220ms ease-out. **[merged]** No overshoot bezier; spring bounce only if the product is playful and the control is not hit tens of times per day. Use `role="switch"` + `aria-checked`, 44px hit target.

---

## 7. Cards and layout

Expand/collapse with Motion `layout` (or FLIP) so size/position animate via transforms. Add `layout` on children that should counter-scale; prefer `layout="position"` when border-radius/text distort. Shared-element: matching `layoutId` across thumbnail ↔ detail.

---

## 8. Motion / React notes (from micro-interaction)

Import from `motion/react` (v11+). Only when the project already uses Motion or the brief needs springs/layout.

```jsx
import {
  motion,
  AnimatePresence,
  Reorder,
  useReducedMotion,
  useDragControls,
  MotionConfig,
} from "motion/react";
```

| Need | Approach |
|---|---|
| Press | `whileTap={{ scale: 0.96 }}` with spring `stiffness: 400, damping: 30` |
| Hover | `whileHover={{ scale: 1.03 }}` only on fine pointers (or CSS media query) |
| Enter/exit | `AnimatePresence` + stable `key`; `mode="wait"` for tabs/routes; `mode="popLayout"` for toast/list remove |
| Reorder | `Reorder.Group` / `Reorder.Item`; optional `useDragControls` handle |
| Magic move | shared `layoutId` |
| Reduced motion | `useReducedMotion()` or `<MotionConfig reducedMotion="user">` |
| High-frequency values | `useMotionValue` + `useSpring`, not React state |

**Exit timing [merged]:** use shorter duration on exit with ease-out (or popLayout spring), not ease-in.

**Performance:** `layout` is measure-heavy; don't put it on hundreds of simultaneous nodes. Under load, prefer full `transform` strings over `x`/`y`/`scale` shorthands (`decision.md`).

Like-button keyframes (`scale: [1, 1.4, 1]`) are fine for rare delight; keep under ~350ms.

---

## 9. Modals and toasts

Follow `recipes.md` (modal centered scale ~0.96; toast edge-symmetric path). Accessibility: focus trap, Escape, `aria-modal`, restore focus. Toast region: `role="status"` (polite) unless the message is an urgent error.

---

## 10. Scroll-linked UI **[merged]**

- **In-view reveal:** IntersectionObserver / `useInView({ once: true })`, marketing only, content visible by default. Prefer clip-path recipe over large `y: 50` fades.
- **Reading progress:** use CSS scroll-driven animations (`animation-timeline: scroll()`) or a ScrollTrigger pattern from `web-motion-scroll`. **Do not** attach `window` scroll listeners that write React state (`taste-rules` Section 7).

---

## 11. Checklists (kept from the catalog)

**Accessibility:** reduced motion; keyboard paths; visible focus; `aria-live` for state; 44px targets; Escape closes overlays; real error text.

**Performance:** GPU properties; no layout thrash; `will-change` only while active; test on a low-end device; lazy-load heavy motion libs below the fold.
