# anime.js

From `animejs` (freshtechbro). Framework-agnostic engine for DOM, CSS, SVG, and JS objects. Good when GSAP is overkill or SVG/stagger choreography is the main job.

**[added]** Sources document the **v3-style** `anime({ targets })` API. anime.js **v4** renamed the entrypoint (`animate`, etc.). Confirm the project's installed major version and map APIs accordingly; examples below follow the source (v3).

## Basics

```js
import anime from 'animejs';

anime({
  targets: '.element',
  translateX: 250,
  opacity: [0, 1],
  duration: 800,
  easing: 'easeOutExpo', // prefer out-expo family for UI
});
```

Targets: CSS selector, NodeList, array, or plain object. Prefer individual transforms (`translateX`, `rotate`, `scale`) over the CSS `transform` string. Animate transform/opacity, not `left`/`width`.

## Timeline

```js
const tl = anime.timeline({ easing: 'easeOutExpo', duration: 750 });
tl.add({ targets: '.a', translateY: [-40, 0], opacity: [0, 1] })
  .add({ targets: '.b', translateY: [-24, 0], opacity: [0, 1] }, '-=500')
  .add({ targets: '.c', scale: [0.96, 1], opacity: [0, 1] }, '-=300');
```

Offsets: `'-=500'` relative before end, `'+=200'` after, absolute numbers for clock time.

## Stagger

```js
anime({
  targets: '.item',
  translateY: [24, 0],
  opacity: [0, 1],
  delay: anime.stagger(80, { from: 'center', grid: [14, 5] }),
  duration: 600,
  easing: 'easeOutQuad',
});
```

**[merged]** Stagger within one list is fine; do not apply the same fade-up to every section on the page (`web-design` uniform-entrance ban).

## SVG

```js
anime({
  targets: 'path',
  strokeDashoffset: [anime.setDashoffset, 0],
  easing: 'easeOutExpo',
  duration: 1600,
  delay: (el, i) => i * 200,
});
```

Morph: keyframe `d` values (matched commands). Path follow: `const path = anime.path('#p');` then `translateX: path('x')`, etc.

## Springs / easing

`easing: 'spring(1, 80, 10, 0)'` (mass, stiffness, damping, velocity). **[merged]** For UI, keep springs critically damped; avoid playful bounce unless gesture-driven. Also: `steps(n)`, `cubicBezier(...)`.

## Playback

`autoplay: false` then `play` / `pause` / `restart` / `reverse` / `seek(ms)`. In React, pause on unmount.

## Scroll

**[merged]** Do not:

```js
window.addEventListener('scroll', () => animation.seek(...));
```

Drive with IntersectionObserver, ScrollTrigger (`web-motion-scroll`), or CSS scroll-driven animations. Seek only from those sources.

## Cleanup / a11y

Pause/remove on unmount. Gate loops under `prefers-reduced-motion`. Prefer CSS for infinite decorative spins. Batch many similar targets in one `anime()` call.
