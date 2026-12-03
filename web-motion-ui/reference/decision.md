# Motion decision framework

Merged from `emil-design-eng`, `animate`, `review-animations`/`STANDARDS.md`, and `improve-animations`/`AUDIT.md` (emilkowalski/skills, MIT), aligned with `web-design` Motion and MERGE-LOG C15. Changes marked **[merged]** / **[added]**.

Before writing animation code, run this sequence in order. Steps 1-2 gate everything.

---

## 1. Should this animate at all?

| Frequency | Decision |
|---|---|
| 100+ times/day (keyboard shortcuts, command palette toggle) | **No animation. Ever.** Stop. |
| Tens of times/day (hover effects, list navigation) | Near-imperceptible only, or nothing |
| Occasional (modals, drawers, toasts) | Standard animation |
| Rare / first-time (onboarding, success, celebration) | Delight budget lives here |

**Never animate keyboard-initiated actions.** They repeat hundreds of times a day; motion makes them feel slow and disconnected. Raycast has no open/close animation; that is correct.

If the request fails this gate, say so plainly and offer the non-motion alternative (instant state change, static affordance). Do not present a menu of motion options.

---

## 2. What is the purpose?

Name it in one of these words before continuing:

- **Feedback** — confirming the interface heard the user
- **Spatial consistency** — showing where something came from or went
- **State indication** — making a state change legible
- **Preventing a jarring change** — bridging content that would otherwise teleport
- **Explanation** — demonstrating how something works (marketing / onboarding only)
- **Delight** — allowed only at the rare / first-time tier

Can't name it? Don't build it. "It looks cool" on a frequently-seen element is a reason to stop.

Also check **function**: data the user is reading or acting on should not move for style. Decorative mouse-tracking belongs on a marketing surface, not on a graph in a banking app.

**[merged]** With `web-design`: every animation still answers "what does this communicate?" Uniform fade-and-slide on every section remains a tell. Sibling stagger inside one list is fine; whole-section fade-on-scroll as a reflex is not.

---

## 3. Pick the tool (cheapest that works)

Walk down; stop at the first that fits.

| Need | Tool |
|---|---|
| Hover, press, color, class/attribute toggle | **CSS transition** |
| Entry on mount, no JS state | **CSS `@starting-style`** |
| Predetermined motion that must stay smooth while the page is busy | **CSS animation** (off main thread) |
| Programmatic control, CSS performance, no library | **WAAPI** (`element.animate()`) |
| Springs, layout animation, exit choreography, gesture-driven values | **Motion** (`motion.dev`) when the project already uses it or the brief needs it |

Don't install a motion library for a fade. Prefer CSS for predetermined motion; JS/springs for dynamic and interruptible motion.

If the task needs a *component* (toast, drawer, command menu, dropdown) rather than an animation, use a maintained primitive (Base UI, Radix, Vaul, Sonner, etc.) instead of hand-rolling focus management.

---

## 4. Properties

- Animate **`transform` and `opacity`** by default. They skip layout and paint.
- **Sanctioned extras** when they stay smooth and match `web-design`: `clip-path`, blur/filter (bounded), mask, shadow/color. Keep expensive effects small.
- **Never casually animate** `width` / `height` / `margin` / `padding` / `top` / `left`. **[merged]** Accordion collapse may use measured height, `interpolate-size`, or `grid-template-rows: 0fr → 1fr`; keep it short (see `recipes.md`).
- **Never `scale(0)`.** Start from `scale(0.9–0.97)` + `opacity: 0`.
- **`transform-origin` at the trigger** for popovers, dropdowns, menus, tooltips (`var(--transform-origin)` in Base UI). **Modals stay centered.**
- Prefer **percentages in `translate()`** (`translateY(100%)` = element's own height).
- In Motion under load, prefer the full **`transform` string** over `x` / `y` / `scale` shorthands (those run on the main thread via rAF and can drop frames).
- **Never drive a child's transform from a CSS variable on the parent** (style recalc storm). Set `transform` on the element directly.
- Name properties in `transition`; never `transition: all`.

---

## 5. Easing, duration, and springs

### Easing decision order

| Situation | Easing |
|---|---|
| Entering or exiting | `ease-out` (strong custom curve) |
| Moving / morphing on screen | `ease-in-out` |
| Hover / color change | `ease` |
| Constant motion (marquee, progress fill) | `linear` |
| Default | `ease-out` |

**Never `ease-in` on UI.** It starts slow and delays the moment the user watches most closely. **[merged]** Exits are still ease-out, but ~75% of enter duration (`web-design` `animate.md`); do not use ease-in for exits.

**Never bounce or elastic CSS easings** (`cubic-bezier` with values outside 0-1 that overshoot). Those are banned in `web-design`. Springs may overshoot only when scoped below.

### Canonical tokens **[merged]**

Extend the project's existing tokens; don't fork a parallel system. **[merged]** `web-design-references` `tokens.md` defines `--ease-out` as `cubic-bezier(0.16, 1, 0.3, 1)` (expo-out). Both curves are strong ease-outs; if the project already has one `--ease-out`, keep it and don't redefine. When none exist, add:

```css
--ease-out: cubic-bezier(0.23, 1, 0.32, 1);        /* strong ease-out for UI */
--ease-in-out: cubic-bezier(0.77, 0, 0.175, 1);    /* on-screen movement */
--ease-drawer: cubic-bezier(0.32, 0.72, 0, 1);     /* iOS-like drawer (Ionic) */
```

These sit in the same exponential ease-out family as `web-design`'s quart / quint / expo examples. Prefer project tokens if they already name that family. Find alternate strong curves at easing.dev or easings.co; don't hand-roll from memory.

### Duration

| Element | Duration |
|---|---|
| Button press feedback | 100–160ms |
| Tooltips, small popovers | 125–200ms |
| Dropdowns, selects | 150–250ms |
| Modals, drawers | 200–500ms |
| Marketing / explanatory | Can be longer (still motivated) |

**UI animations stay under 300ms** unless justified (drawer settle, marketing beat). Product register in `web-design` `animate.md`: most transitions 150–250ms; no page-load choreography on task UIs.

Exit faster than enter (~75%). After the first tooltip in a group is open, subsequent tooltips skip delay and animation (`data-instant`).

### Springs **[merged]** (override scoped to gestures)

Use springs when motion is drag-with-momentum, interruptible / reversible mid-flight, "alive" (Dynamic Island-like), or decorative mouse-tracking on marketing surfaces.

```js
{ type: "spring", duration: 0.5, bounce: 0.2 }           // Apple-style (preferred)
{ type: "spring", mass: 1, stiffness: 100, damping: 10 } // traditional physics
```

**Defaults:** critically damped for most UI (`bounce: 0` / damping ratio `1.0`). Visible bounce (`0.1–0.3`, or damping ~`0.8`) **only when the gesture carried momentum** (flick, throw, drag release). Overshoot on a menu that just faded in is wrong.

Snappy UI spring alternative when Motion is already in the tree: `stiffness: 400, damping: 30` (press / layout). See `gestures.md` for Apple damping/response tables and velocity handoff.

---

## 6. Interruption and exit

- **Transitions, not keyframes**, for anything triggered rapidly (toasts, toggles). Transitions retarget; keyframes restart from zero.
- **Springs for gestures** (carry velocity through interruption).
- **Exit the way it entered** (symmetric path). Toast in from bottom leaves through the bottom.
- **Asymmetric timing where the user is deciding:** slow deliberate phase (hold-to-confirm 2s linear), snappy system response (200ms ease-out).
- Prefer **CSS transitions / `@starting-style` / WAAPI** for predetermined motion; JS springs for dynamic gesture-driven motion.

---

## 7. Reduced motion and pointer gating

Ships with every animation. **[merged]** Tiered approach (from `web-design-references` accessibility Section 7): remove large movement, keep meaning. Do **not** use a global `* { animation-duration: 0.01ms !important }` kill switch; it breaks loaders and anything waiting on `animationend`. Full tiers: `web-motion-performance`.

```css
@media (prefers-reduced-motion: reduce) {
  .element {
    /* keep opacity/color; drop transform-based travel */
    animation: fade 0.2s ease;
    transition: opacity 0.2s ease, color 0.2s ease;
  }
}

@media (hover: hover) and (pointer: fine) {
  .element:hover { transform: scale(1.03); } /* touch fires false hovers */
}
```

```jsx
const reduce = useReducedMotion();
const closedX = reduce ? 0 : "-100%";
```

Also respect `prefers-reduced-transparency` and `prefers-contrast` when using frosted chrome (`gestures.md` materials; `web-design-styles` `glass.md`).

**Hover scale cap [merged]:** UI controls ≤ `1.03`; marketing media zoom ≤ `1.05`. Larger scales read as the AI hover reflex.

---

## 8. Perceived performance (short)

- Under ~80ms feels instant for micro-feedback.
- Fast spinner, 180ms select, and instant subsequent tooltips make the app *feel* faster at the same load time.
- Optimistic UI for low-stakes actions; never for payments or destructive ops.
- Preemptive transitions and skeleton fades beat waiting for full readiness.

---

## 9. Never ship

| Never | Instead |
|---|---|
| `transition: all` | Name exact properties |
| `transform: scale(0)` entrance | `scale(0.95)` + `opacity: 0` |
| `ease-in` on UI | `ease-out` / strong custom curve |
| Bounce / elastic CSS easing | Exponential ease-out; spring bounce only on momentum gestures |
| Animation on keyboard / 100+/day action | No animation |
| UI duration > 300ms with no reason | 150–250ms |
| `transform-origin: center` on trigger-anchored popover | `var(--transform-origin)` (modals exempt) |
| Keyframes on toasts / rapid toggles | CSS transitions |
| Animating layout props casually | `transform` / `opacity` / FLIP / grid rows |
| Motion `x`/`y`/`scale` under load | Full `transform` string |
| Ungated `:hover` motion | `@media (hover: hover) and (pointer: fine)` |
| Missing `prefers-reduced-motion` | Gentler variant, not zero |
| Everything entering at once (occasional lists) | 30–80ms stagger |
| Uniform section fade-up on scroll | One orchestrated moment; content visible by default |
| `window` scroll listeners for animation | IntersectionObserver, CSS scroll-driven, or GSAP ScrollTrigger (`web-motion-scroll`) |
| Custom mouse cursors | System cursor (`taste-rules` Section 8) |

---

## 10. Feel-check and cohesion

When feel can't be judged from code: play at 2–5× duration or DevTools animation inspector, step frame-by-frame, test gestures on a real device, review the next day with fresh eyes.

Match motion to personality: playful may use slight spring bounce on rare moments; a dashboard stays crisp and fast. Cohesion beats novelty. When unsure whether motion feels right, the strongest move is often to delete it.

### Component craft (Sonner principles, condensed)

Good defaults over option sprawl; handle edge cases invisibly (pause timers when tab hidden; pointer capture during drag); name and motion should match the component's mood; opacity + height pairing in lists is trial-and-error until it feels right.
