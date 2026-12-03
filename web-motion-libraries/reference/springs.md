# React Spring + Popmotion (React-only)

From `react-spring-physics` (freshtechbro). Physics springs that stay interruptible and preserve velocity. Prefer Motion for most React UI; reach for React Spring when gesture momentum and spring chaining are the product feel.

## Install

```bash
npm i @react-spring/web
# optional low-level: npm i popmotion
```

## useSpring

```jsx
import { useSpring, animated, config } from '@react-spring/web';

const [springs, api] = useSpring(() => ({
  from: { opacity: 0, y: 16 },
  to: { opacity: 1, y: 0 },
  config: { mass: 1, tension: 210, friction: 28 }, // stiff-ish, low bounce
}), []);

return <animated.div style={springs} />;
```

Object form auto-updates; function form + `api.start` for imperative / velocity:

```jsx
api.start({
  x: 0,
  velocity: springs.x.getVelocity(),
  config: { tension: 200, friction: 26 },
});
```

## Presets

| Preset | Feel | Use under web-design |
|---|---|---|
| `config.default` | Balanced | OK if friction keeps overshoot small |
| `config.gentle` | Soft | OK |
| `config.stiff` | Snappy | Preferred for UI |
| `config.wobbly` | Bouncy | **Gesture momentum only** **[merged]** |
| `config.slow` / `molasses` | Heavy | Rare |

Tuning: mass = weight; tension = speed; friction = kill bounce. Higher friction for professional UI.

## Trails / transitions

- `useTrail(n, props)` for staggered siblings (one group).
- `useTransition(items, { from, enter, leave, keys })` for enter/exit lists.
- Prefer animating opacity/transform; height collapse only for accordion-style panels (`web-motion-ui` exception).

## Scroll / in-view

`useScroll` / `useInView` from `@react-spring/web` (not `window` scroll listeners).

## Reduced motion

```jsx
import { Globals } from '@react-spring/web';
useEffect(() => {
  const mq = window.matchMedia('(prefers-reduced-motion: reduce)');
  const apply = () => Globals.assign({ skipAnimation: mq.matches });
  apply();
  mq.addEventListener('change', apply);
  return () => mq.removeEventListener('change', apply);
}, []);
```

## Popmotion

Low-level `spring`, `inertia` for drag-end snap / decay when you are outside React Spring's hooks. Compose with `modifyTarget` for grid snap.

## Pitfalls

- Missing deps array on function `useSpring` → new spring every render.
- Mutating spring values instead of `api.start`.
- Animating complex transform strings; split to numbers.
- `@react-spring/three` / R3F paths: stacks out of scope for this collection; do not recreate (`web-3d`).
