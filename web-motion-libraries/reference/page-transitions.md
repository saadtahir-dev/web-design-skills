# Page transitions

**[merged]** Prefer the **View Transitions API** for page and route transitions. Astro supports it natively. Barba.js and Motion AnimatePresence are fallbacks for specific stacks. Sources: `page-transition-animation` (iart-ai), `barba-js` (freshtechbro).

Durations: ~0.2–0.4s. Entrances ease-out expo; exits ease-in or short crossfade. Under reduced motion: instant or opacity-only.

## 1. View Transitions API (default)

Browser captures before/after snapshots. Minimal JS. Shared elements via `view-transition-name`.

### CSS (MPA / same-document where supported)

```css
@view-transition { navigation: auto; }

::view-transition-old(root) { animation: vt-fade 0.25s both reverse; }
::view-transition-new(root) { animation: vt-fade 0.25s both; }
@keyframes vt-fade { from { opacity: 0; } to { opacity: 1; } }

@media (prefers-reduced-motion: reduce) {
  ::view-transition-old(root),
  ::view-transition-new(root) { animation: none; }
}
```

### SPA / router push

```js
function navigate(href, routerPush) {
  if (document.startViewTransition) {
    document.startViewTransition(() => routerPush(href));
  } else {
    routerPush(href);
  }
}
```

### Shared element

Same `view-transition-name` on both pages (must be unique on the page at once):

```css
.cover { view-transition-name: cover-hero; }
```

### Astro

Use Astro's built-in View Transitions (`<ClientRouter />` / `Transition` APIs per current Astro docs). Prefer that over Barba inside Astro.

### Next.js: `next-view-transitions`

```tsx
import { ViewTransitions } from 'next-view-transitions';
import { Link } from 'next-view-transitions';

export default function RootLayout({ children }) {
  return (
    <ViewTransitions>
      <html lang="en"><body>{children}</body></html>
    </ViewTransitions>
  );
}
```

Always guard `document.startViewTransition`. Support is uneven; fallback is instant navigation.

## 2. When to use something else

| Situation | Choice |
|---|---|
| Crossfade / shared element, modern browsers | View Transitions |
| Astro site | Astro View Transitions |
| Multi-page site, no framework router, need AJAX container swap | Barba.js (§3) |
| React app needing orchestrated/staggered exit per element | Motion AnimatePresence (§4) |
| Next App Router exit never fires | FrozenRouter pattern (§4), or switch to View Transitions |

## 3. Barba.js (MPA AJAX fallback)

Framework-agnostic. Hijacks links, fetches HTML, swaps `[data-barba="container"]`. Pair animations with GSAP. Do **not** default to Barba when View Transitions or a framework router already covers the case.

### DOM contract

```html
<body data-barba="wrapper">
  <header><!-- persistent --></header>
  <main data-barba="container" data-barba-namespace="home">...</main>
  <footer><!-- persistent --></footer>
</body>
```

### Minimal fade

```js
import barba from '@barba/core';
import gsap from 'gsap';

barba.init({
  transitions: [{
    name: 'fade',
    async leave({ current }) {
      await gsap.to(current.container, {
        opacity: 0, duration: 0.35, ease: 'power3.in',
      });
    },
    async enter({ next }) {
      gsap.set(next.container, { opacity: 0 });
      await gsap.to(next.container, {
        opacity: 1, duration: 0.35, ease: 'power3.out',
      });
    },
  }],
});
```

Hooks order (every nav): `before` → `beforeLeave` → `leave` → `afterLeave` → `beforeEnter` → `enter` → `afterEnter` → `after`. Always **return** the GSAP tween / await it. Clean listeners in `beforeLeave` / view hooks. Prefetch: `@barba/prefetch`. Head updates: `@barba/head` or manual title/meta. Sync crossfade needs absolute positioning of containers to avoid layout jump. Container `min-height: 100dvh` to limit CLS.

Views: namespace-specific `afterEnter` / `beforeLeave` for page script init/teardown.

**[merged]** Use `100dvh` not `100vh` for full-height containers (`web-design`). Prefer `power3.out` / expo over `power2.inOut` for UI.

## 4. Motion + Next App Router (React-only fallback)

**Problem:** App Router unmounts the old route before AnimatePresence can run `exit`. Fix with persistent keyed `AnimatePresence` + **FrozenRouter** (snapshots `LayoutRouterContext`), or prefer View Transitions instead.

```tsx
// app/template.tsx — remounts per nav; good host for enter
'use client';
import { AnimatePresence } from 'motion/react';
import { usePathname } from 'next/navigation';
import { FrozenRouter } from './frozen-router';
import { PageTransition } from './page-transition';

export default function Template({ children }: { children: React.ReactNode }) {
  const pathname = usePathname();
  return (
    <AnimatePresence mode="wait" initial={false}>
      <PageTransition key={pathname}>
        <FrozenRouter>{children}</FrozenRouter>
      </PageTransition>
    </AnimatePresence>
  );
}
```

```tsx
// frozen-router.tsx — LayoutRouterContext is a Next internal; path may change across versions
'use client';
import { useContext, useRef } from 'react';
import { LayoutRouterContext } from 'next/dist/shared/lib/app-router-context.shared-runtime';

export function FrozenRouter({ children }: { children: React.ReactNode }) {
  const context = useContext(LayoutRouterContext);
  const frozen = useRef(context).current;
  return (
    <LayoutRouterContext.Provider value={frozen}>
      {children}
    </LayoutRouterContext.Provider>
  );
}
```

PageTransition: opacity + small `y`/`x` with ease `[0.22, 1, 0.36, 1]` (expo-ish). Honor `useReducedMotion()`. Crossfade without `mode="wait"`: stack with `grid-area: 1 / 1`.

Debug checklist: wrapper stays mounted; `key={pathname}`; direct `motion.*` child; `'use client'`; FrozenRouter if content flash.

## 5. Decision summary

| Factor | View Transitions | Barba | Motion route wrapper |
|---|---|---|---|
| Bundle | Native | Small + GSAP | Motion |
| Shared element | Native `view-transition-name` | Manual | `layoutId` |
| Orchestration | Limited | Full (GSAP) | Full |
| Best for | Default / Astro / simple morph | Classic MPA | React apps needing element exits |
