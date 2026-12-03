# Gestures and fluid motion

Merged from `apple-design` and the gesture sections of `emil-design-eng` / `animate` (emilkowalski/skills, MIT). Distilled from Apple WWDC talks (especially *Designing Fluid Interfaces*, 2018) and translated for the web. Typography and the eight Apple design principles that duplicate `web-design` were dropped; see MERGE-LOG.

The through-line: motion starts from the **current on-screen value**, inherits the user's **velocity**, projects **momentum** forward, and can be **grabbed and reversed** at any instant. Springs make that natural.

---

## 1. Response — kill latency

- Respond on **pointer-down**, not on release. Highlight a button the instant it's pressed.
- Audit debounces, artificial timers, transition waits, and the ~300ms tap delay.
- Feedback must be **continuous during** a drag/slider/drawer, not only at the end.

```css
.button:active {
  transform: scale(0.97);
  transition: transform 100ms var(--ease-out);
}
```

---

## 2. Direct manipulation — 1:1 tracking

Touch and content move together. Respect the grab offset (don't snap to center on grab).

- Pointer Events + `setPointerCapture` so tracking continues outside bounds.
- Keep a short velocity/position history (last few `pointermove` events) for release.

```js
el.addEventListener("pointerdown", (e) => {
  el.setPointerCapture(e.pointerId);
  const grabOffset = e.clientY - el.getBoundingClientRect().top;
  // track position + timestamp history for velocity
});
```

---

## 3. Interruptibility

Every animation must be redirectable mid-flight. Never lock out input during a transition.

- Always animate from the **presentation (live) value**, never the logical target (avoids a jump on interrupt).
- Avoid CSS transitions and `@keyframes` for **gesture-driven** motion; use springs that re-target from current velocity.
- On reverse, **blend velocity** — don't hard-cut (the "brick wall").
- Decompose 2D motion into **independent X and Y springs**.

---

## 4. Springs (Apple parameters)

Think **damping ratio** + **response**, not mass/stiffness/damping, when possible:

- **Damping `1.0`** — critically damped, no bounce (default UI).
- **Damping ~`0.8`** — slight overshoot, **only when the gesture carried momentum**.
- **Response** — how quickly the value approaches the target (seconds). Not a fixed duration; settle time emerges.

| Interaction | Damping | Response |
|---|---|---|
| Move / reposition (e.g. PiP) | `1.0` | `0.4` |
| Rotation | `0.8` | `0.4` |
| Drawer / sheet | `0.8` | `0.3` |

Web mapping (Motion):

```js
import { animate } from "motion";

animate(el, { y: 0 }, { type: "spring", bounce: 0, duration: 0.4 });
animate(el, { y: target }, { type: "spring", bounce: 0.2, duration: 0.4 }); // after a flick
```

**[merged]** Aligns with `web-design` C15 and `decision.md`: springs for gesture/interruptible/decorative tracking; no bounce/elastic as CSS easing for ordinary UI.

Decorative mouse-tracking: interpolate with `useSpring` rather than binding raw mouse → style (direct feels artificial). Skip on functional data views.

---

## 5. Velocity handoff

When a gesture ends, the animation continues at the finger's exact velocity (no seam).

Pass release velocity into the spring. Some APIs want relative velocity:

```
relativeVelocity = gestureVelocity / (targetValue − currentValue)
```

Motion often takes absolute px/s via a `velocity` option; hand it the raw value when the API allows.

---

## 6. Momentum projection

Don't snap to the nearest boundary from the release *point*. Project the resting position from velocity, then snap to the target nearest that projection.

```js
// decelerationRate ≈ 0.998 normal; 0.99 snappier
function project(initialVelocity /* px/s */, decelerationRate = 0.998) {
  return ((initialVelocity / 1000) * decelerationRate) / (1 - decelerationRate);
}

const projectedEndpoint = currentPosition + project(releaseVelocity);
const target = nearestSnapPoint(projectedEndpoint);
animateSpringTo(target, { velocity: releaseVelocity });
```

Use the exponential-decay form above (Apple sample), not textbook `v²/(2·decel)`. Same idea as good bottom sheets and carousels (Vaul, Embla).

---

## 7. Spatial consistency

- Enter and exit along the **same path**.
- Anchor menus/popovers/sheets to their **trigger** (`transform-origin`).
- Mirror easing on reversible transitions (inverse cubic-bezier control points) when not using springs.

Hint intermediate frames toward the outcome (Control Center modules "grow up and out toward the finger").

---

## 8. Rubber-banding

Progressive resistance past an edge; never a hard stop.

```js
function rubberband(overshoot, dimension, constant = 0.55) {
  return (overshoot * dimension * constant) / (dimension + constant * Math.abs(overshoot));
}
```

Also: friction instead of refusing over-drag; multi-touch protection after drag starts; hysteresis ~10px before committing drag direction; detect plausible gestures in parallel, then cancel losers.

---

## 9. Frame-level smoothness

- Animate compositor-friendly properties (`transform`, `opacity`); hint `will-change` only when motion is imminent.
- For very fast travel, a subtle motion blur/stretch can encode speed better than a hard streak.
- `requestAnimationFrame` is the display-synced clock; don't use it to write framework state from scroll (banned in `taste-rules` Section 7).

---

## 10. Materials during gesture UI **[merged]**

Translucent chrome for nav/toolbars/sheets is allowed only on the navigation layer and overlays (`web-design-styles` `glass.md`). Never glass on content. Don't stack light translucent surfaces on each other.

- Materialize glass: animate blur radius + scale together on enter/exit, not opacity alone.
- Dim with a scrim for modal tasks; parallel panels may use translucency without a scrim.
- Honor `prefers-reduced-transparency` (solidify frost) and `prefers-contrast`.

---

## 11. Multimodal feedback (when available)

1. **Causality** — feedback on the causal event.
2. **Harmony** — visual, sound, haptic on the same frame (Vibration API if used).
3. **Utility** — only meaningful moments (success, error, commit, snap).

---

## 12. Reduced motion (gesture context)

Replace slides/springs/parallax with short opacity cross-fades. Drop elastic/overshoot. Avoid full-viewport moving backgrounds and slow looping oscillations (~0.2 Hz). Large moving objects: semi-transparent while traveling, or fade out during a large reposition.

```css
@media (prefers-reduced-motion: reduce) {
  .sheet {
    transition: opacity 200ms ease;
    transform: none !important;
  }
}
@media (prefers-reduced-transparency: reduce) {
  .toolbar {
    background: white;
    backdrop-filter: none;
  }
}
```

---

## Quick reference

| Need | Technique | Value |
|---|---|---|
| Default UI spring | Critically damped | `bounce: 0`, `duration: 0.3–0.4` |
| Momentum / flick spring | Slight bounce | `bounce: ~0.2`, `duration: 0.3–0.4` |
| Flick landing | Project momentum | `current + (v/1000)·d/(1−d)`, `d ≈ 0.998` |
| Interrupt | Start from live transform | read presentation value |
| 1:1 drag | Pointer capture + grab offset | — |
| Boundary | Rubber-band | progressive resistance |
| Dismiss flick | Velocity | `> ~0.11` or distance threshold |
