# Motion / Framer Motion (React-only)

From `motion-framer` (freshtechbro). Production React animation: declarative `motion.*`, variants, gestures, layout, AnimatePresence. Import from `motion/react` (or legacy `framer-motion`).

## Core

```jsx
import { motion, AnimatePresence, useReducedMotion } from 'motion/react';

<motion.div
  initial={{ opacity: 0, y: 12 }}
  animate={{ opacity: 1, y: 0 }}
  transition={{ duration: 0.35, ease: [0.22, 1, 0.36, 1] }}
/>
```

- `initial={false}` skips mount animation.
- Prefer transform props (`x`, `y`, `scale`, `rotate`) over `left`/`top`/`width`.
- **[merged]** UI hover scale ≤ 1.03; marketing media ≤ 1.05; wrap hover in fine-pointer media queries where CSS is used.

## Variants and stagger

```jsx
const list = {
  hidden: { opacity: 0 },
  show: { opacity: 1, transition: { staggerChildren: 0.08 } },
};
const item = { hidden: { opacity: 0, y: 12 }, show: { opacity: 1, y: 0 } };

<motion.ul variants={list} initial="hidden" animate="show">
  {rows.map((r) => (
    <motion.li key={r.id} variants={item} />
  ))}
</motion.ul>
```

One orchestrated group only; not every section.

## Gestures

`whileHover`, `whileTap`, `whileFocus`, `whileDrag`, `whileInView`. Gesture-specific transition goes **inside** the gesture prop. Drag: `drag`, `dragConstraints`, `dragElastic` (keep elastic subtle). Events expose `point` / `offset` / `velocity`.

## AnimatePresence

Required for exit. Child needs a stable `key`. Lists: key each item; optional `layout` for reflow.

```jsx
<AnimatePresence>
  {open && (
    <motion.div key="modal" initial={{ opacity: 0 }} animate={{ opacity: 1 }} exit={{ opacity: 0 }} />
  )}
</AnimatePresence>
```

Route exits: see `page-transitions.md` (FrozenRouter or View Transitions).

## Layout / layoutId

`layout`, `layout="position"`, `layout="size"`. Shared underline / morph: same `layoutId`. Use sparingly (global tracking cost).

## Scroll into view

```jsx
<motion.div
  initial={{ opacity: 0, y: 24 }}
  whileInView={{ opacity: 1, y: 0 }}
  viewport={{ once: true, amount: 0.4 }}
/>
```

Reveals enhance already-visible content; do not gate critical copy on animation classes alone.

## Springs

```jsx
transition={{ type: 'spring', stiffness: 300, damping: 30, mass: 1 }}
// or visualDuration + bounce for Motion's newer API
```

**[merged]** Critically damped by default (`damping` high enough to kill visible bounce). Wobbly presets only for gesture momentum handoff (`web-motion-ui` / C15). No CSS `bounce`/`elastic` easings.

## Hooks

`useAnimate` (scoped sequences + `stagger`), `useSpring`, `useInView`, `useReducedMotion`, `useMotionValue` / `useTransform`.

## Reduced motion

```jsx
const reduce = useReducedMotion();
transition={reduce ? { duration: 0 } : { duration: 0.3, ease: [...] }}
```

## Pitfalls

- Exit without AnimatePresence / without `key`.
- Animating layout props for general motion.
- Overusing `layout` on large lists.
- Mixing GSAP tweens and Motion on the same node's transform.
- Source "combine with R3F" patterns: R3F was out of scope for this collection; do not recreate (see `web-3d`).

## Scripts / starters

Source Python generators and Vite starters were not copied (low value vs docs; see MERGE-LOG). Use official Motion docs for edge APIs.
