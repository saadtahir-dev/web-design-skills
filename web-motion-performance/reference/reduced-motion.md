# Tiered reduced motion

Merged from `accessible-animation` (+ `references/patterns.md`, iart-ai/web-animation-skills, MIT), corrected against `web-design-references/reference/accessibility.md` Section 7 and `web-motion-ui` decision Section 7. Changes marked **[merged]** / **[added]**.

Honor `prefers-reduced-motion: reduce` as graceful degradation, not a kill switch. The OS setting (macOS: Settings > Accessibility > Display > Reduce motion; Windows: Settings > Accessibility > Visual effects > Animation effects; iOS/Android equivalents) signals that vestibular-triggering motion causes nausea, dizziness, or migraines. Remove dangerous motion; keep orientation cues and meaning.

## 1. Three tiers

Sort every animation before shipping:

| Tier | What | Under `reduce` |
|---|---|---|
| **1 — Remove** | Vestibular triggers: parallax; large-area slides/translates across the viewport; scale/zoom of large elements; 3D rotation and spin; continuous auto-playing carousels/marquees; smooth-scroll hijacking (Lenis/Locomotive); scroll-jacked pinned scenes; motion-path; anything that moves a large portion of the screen or implies depth/self-motion | Off / static / don't instantiate |
| **2 — Soften** | Small entrances with displacement (pop-in, short slide-up) | Replace travel with a short opacity fade (≤200ms); reduce distance and duration so elements don't teleport |
| **3 — Keep** | Opacity fades, color/background transitions, focus-ring transitions, loading indicators, motion essential to meaning (WCAG allows essential animation) | Keep (shorten if >300ms) |

Avoid by default even when motion is allowed: large parallax, continuous rotation, big zooms, perspective swings (`accessibility.md` Section 7).

## 2. Ban: global duration nuke **[merged]**

Do **not** ship:

```css
/* BANNED — breaks loaders, focus transitions, and JS waiting on animationend */
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    transition-duration: 0.01ms !important;
  }
}
```

Why: `web-design-references` accessibility Section 7 already rejected this pattern. It flattens Tier 3 feedback, freezes essential spinners into invisibility, and still needs per-component overrides to be correct — so the "safety net" is the bug.

**[added]** If a *specific* element must fire `transitionend`/`animationend` at near-zero duration (legacy JS), set `0.01ms` on that selector only — never as a universal `*`. Prefer fixing the waiter to not depend on a fake duration.

Also under `reduce`: set `scroll-behavior: auto` on `html` (not via a universal property wipe), and force `animation-iteration-count: 1` (or `animation: none`) on known infinite loops (marquees, spins) so they don't churn at micro-duration.

## 3. CSS: intentional overrides

Write full motion as the default, then override under `reduce`. Prefer the positive query to opt elaborate effects **in**:

```css
/* Visible and static by default — safest for elaborate effects */
.hero { opacity: 1; }
@media (prefers-reduced-motion: no-preference) {
  .hero { animation: hero-enter 800ms var(--ease-out) both; }
}

.card {
  transition:
    transform 400ms var(--ease-out),
    opacity 400ms var(--ease-out),
    background-color 200ms var(--ease-out);
}

@media (prefers-reduced-motion: reduce) {
  .card {
    /* Tier 2: drop transform travel, keep opacity + color (Tier 3) */
    transition: opacity 150ms var(--ease-out), background-color 150ms var(--ease-out);
  }
  .parallax-layer { transform: none !important; } /* Tier 1 */
  .hero-zoom { animation: none !important; }      /* Tier 1 */
  html { scroll-behavior: auto; }
}
```

Use the project's ease-out tokens (`web-design` / `web-motion-ui`); no bounce or elastic CSS.

## 4. JS: matchMedia gating

CSS cannot gate GSAP, Framer `animate`, canvas/WebGL, or Lenis. Read the same signal and listen for live changes (users toggle the OS setting without reload).

```js
const REDUCE_QUERY = "(prefers-reduced-motion: reduce)";

export function prefersReducedMotion() {
  return typeof window !== "undefined"
    && window.matchMedia?.(REDUCE_QUERY).matches;
}

export function onReducedMotionChange(cb) {
  const mq = window.matchMedia(REDUCE_QUERY);
  const handler = (e) => cb(e.matches);
  mq.addEventListener("change", handler);
  return () => mq.removeEventListener("change", handler);
}
```

### Reusable controller

```js
const REDUCE = "(prefers-reduced-motion: reduce)";

export function createMotionController() {
  const mq = window.matchMedia(REDUCE);
  const listeners = new Set();
  mq.addEventListener("change", () => listeners.forEach((fn) => fn(mq.matches)));

  return {
    get reduced() { return mq.matches; },
    subscribe(fn) {
      listeners.add(fn);
      fn(mq.matches);
      return () => listeners.delete(fn);
    },
    pick(variants) { return mq.matches ? variants.reduced : variants.full; },
  };
}

const motion = createMotionController();
const opts = motion.pick({
  full:    { translateY: ["40px", "0"], opacity: [0, 1], duration: 500 },
  reduced: { opacity: [0, 1], duration: 150 },
});
```

### GSAP matchMedia (auto-revert on change)

```js
import gsap from "gsap";
import { ScrollTrigger } from "gsap/ScrollTrigger";
gsap.registerPlugin(ScrollTrigger);

const mm = gsap.matchMedia();

mm.add({
  motionOK: "(prefers-reduced-motion: no-preference)",
  motionReduce: "(prefers-reduced-motion: reduce)",
}, (ctx) => {
  const { motionOK } = ctx.conditions;

  if (motionOK) {
    gsap.to(".parallax-layer", {
      yPercent: -30,
      ease: "none",
      scrollTrigger: { trigger: ".section", scrub: true },
    });
    gsap.from(".card", {
      y: 60, opacity: 0, stagger: 0.1,
      scrollTrigger: { trigger: ".grid", start: "top 80%" },
    });
  } else {
    // Tier 1 parallax gone; Tier 2 cards cross-fade in place
    gsap.from(".card", {
      opacity: 0, duration: 0.15, stagger: 0.03,
      scrollTrigger: { trigger: ".grid", start: "top 80%" },
    });
  }
});

// SPA route change: mm.revert();
```

Scroll-driven construction details: `web-motion-scroll`. Here the rule is only: gate with `matchMedia`, no `window` scroll listeners.

### Lenis / smooth-scroll hijack (Tier 1)

Do not instantiate under reduce; destroy/recreate on live toggle; restore native scroll.

```js
import Lenis from "lenis";

let lenis = null;
let rafId = null;

function startLenis() {
  if (lenis) return;
  lenis = new Lenis({ smoothWheel: true });
  const loop = (t) => { lenis.raf(t); rafId = requestAnimationFrame(loop); };
  rafId = requestAnimationFrame(loop);
}
function stopLenis() {
  if (!lenis) return;
  cancelAnimationFrame(rafId);
  lenis.destroy();
  lenis = null;
  document.documentElement.style.removeProperty("scroll-behavior");
}

const mq = window.matchMedia("(prefers-reduced-motion: reduce)");
function sync() { mq.matches ? stopLenis() : startLenis(); }
mq.addEventListener("change", sync);
sync();
```

Prefer native scroll when the brief does not require hijacking (`web-design` / `web-motion-scroll`).

### React hook (and Framer)

```jsx
import { useState, useEffect } from "react";

export function useReducedMotion() {
  const query = "(prefers-reduced-motion: reduce)";
  const get = () =>
    typeof window !== "undefined" && window.matchMedia
      ? window.matchMedia(query).matches
      : false;
  const [reduced, setReduced] = useState(get);

  useEffect(() => {
    const mq = window.matchMedia(query);
    const onChange = () => setReduced(mq.matches);
    onChange();
    mq.addEventListener("change", onChange);
    return () => mq.removeEventListener("change", onChange);
  }, []);

  return reduced;
}
```

SSR: default to motion (`false`) and sync in an effect to avoid hydration mismatch. Framer Motion also ships `useReducedMotion` and `MotionConfig reducedMotion="user"` (drops transform/layout on descendants, keeps opacity) — use when the stack is React/Motion; Astro sites stay on CSS + `matchMedia` / GSAP.

```jsx
import { MotionConfig, motion } from "framer-motion";

export function App() {
  return (
    <MotionConfig reducedMotion="user">
      <motion.section
        initial={{ opacity: 0, y: 80 }}
        animate={{ opacity: 1, y: 0 }}
        transition={{ duration: 0.6 }}
      />
    </MotionConfig>
  );
}
```

## 5. WCAG mapping

- **2.3.3 Animation from Interactions (AAA).** Interaction-triggered motion must be disable-able unless essential. Honoring `prefers-reduced-motion` with tiering is the standard technique (C39).
- **2.2.2 Pause, Stop, Hide (A).** Auto-playing motion lasting >5s needs a pause/stop control regardless of the media query. Auto-carousels and marquees fail without it.

### Marquee / carousel with pause

```html
<div class="marquee" data-playing="true">
  <button type="button" class="marquee__toggle" aria-pressed="false">Pause</button>
  <ul class="marquee__track"><!-- items --></ul>
</div>
```

```css
.marquee__track { animation: scroll-left 20s linear infinite; }
.marquee[data-playing="false"] .marquee__track { animation-play-state: paused; }

@media (prefers-reduced-motion: reduce) {
  .marquee__track { animation-play-state: paused; } /* stopped by default */
}

@keyframes scroll-left { to { transform: translateX(-50%); } }
```

```js
const root = document.querySelector(".marquee");
const btn = root.querySelector(".marquee__toggle");
if (window.matchMedia("(prefers-reduced-motion: reduce)").matches) {
  root.dataset.playing = "false";
  btn.textContent = "Play";
  btn.setAttribute("aria-pressed", "true");
}
btn.addEventListener("click", () => {
  const playing = root.dataset.playing === "true";
  root.dataset.playing = String(!playing);
  btn.textContent = playing ? "Play" : "Pause";
  btn.setAttribute("aria-pressed", String(playing));
});
```

`linear` is acceptable for continuous marquees; UI transitions stay ease-out (`web-design`).

## 6. Quick reference

| Motion type | Tier | Reduced behavior |
|---|---|---|
| Parallax / depth | 1 | Remove (`transform: none` / don't create) |
| Large slide / translate | 1 | Remove or replace with fade |
| Scale / zoom (large) | 1 | Remove |
| Spin / 3D rotate | 1 | Remove (`animation: none`) |
| Auto carousel / marquee | 1 | Stop by default + pause control (2.2.2) |
| Smooth-scroll hijack | 1 | Don't instantiate |
| Small slide / pop-in | 2 | Cross-fade ≤200ms |
| Opacity fade | 3 | Keep (shorten if long) |
| Color / focus-ring | 3 | Keep |
| Loading spinner | 3 | Keep (essential feedback) |

## 7. Gotchas

- Global `*` duration resets over-remove Tier 3 and break loaders — banned here.
- `animation-duration: 0s` can skip `animationend`/`transitionend`; if a single waiter needs a near-zero duration, use `0.01ms` on that element only.
- Forgetting `animation-iteration-count: 1` (or `animation: none`) on infinite loops leaves them spinning.
- No media query covers JS/canvas/WebGL — gate with `matchMedia` or the loop never stops.
- OS toggle does not reload the page; without a `change` listener the page stays stale.
- SSR: don't read `matchMedia` during render; sync in an effect.
- Also respect `prefers-reduced-transparency` / `prefers-contrast` when shipping frosted chrome (`web-design-styles` `glass.md`).
