# GSAP core and timelines

Framework-agnostic GSAP basics for scroll pages. For ScrollTrigger, see `scrolltrigger.md`. Performance deep-dives → `web-motion-performance`.

## When to use GSAP

Prefer GSAP when you need timeline sequencing, runtime control (pause / reverse / seek), scrubbed scroll, SVG morph/draw, or coordinated multi-element motion. CSS is enough for simple UI transitions (`web-motion-ui`).

GSAP is free for commercial use (including formerly Club plugins). Install: `npm install gsap`. Do not suggest private GreenSock registries or Club auth tokens (outdated).

## Tween methods

- `gsap.to(targets, vars)` — from current to `vars` (most common)
- `gsap.from(targets, vars)` — from `vars` to current (entrances)
- `gsap.fromTo(targets, fromVars, toVars)` — both ends explicit
- `gsap.set(targets, vars)` — instant (duration 0)
- `gsap.quickTo(el, prop, vars)` — reusable setter for high-frequency updates (pointer follow)

Property names in **camelCase** (`backgroundColor`, `rotationX`). Prefer transform aliases over the raw `transform` string:

| GSAP | Note |
|---|---|
| `x`, `y`, `z` | translate (px default) |
| `xPercent`, `yPercent` | % translate; works on SVG |
| `scale`, `scaleX`, `scaleY` | |
| `rotation`, `rotationX/Y` | deg default; `_short` / `_cw` / `_ccw` suffixes |
| `skewX`, `skewY` | |
| `transformOrigin` | |
| `autoAlpha` | opacity + `visibility:hidden` at 0 (prefer over raw opacity for fades) |

Relative values: `x: "+=20"`, `rotation: "-=30"`. Do **not** animate layout props (`top`/`left`/`width`/`height`) when transforms can do the job.

Other useful vars: `duration` (default 0.5s), `delay`, `stagger` (number or `{ amount, from }`), `overwrite` (`false` / `true` / `"auto"`), `repeat`, `yoyo`, `clearProps`, callbacks (`onComplete`, …). Function-based values run once per target on first render.

**immediateRender:** default `true` for `from()` / `fromTo()`. When stacking multiple from/fromTo on the same property, set `immediateRender: false` on later tweens.

## Easing **[merged]**

Built-in string eases are available in GSAP. Under `web-design` this skill **bans bounce and elastic** for shipped UI and brand motion:

- Prefer `power2.out` / `power3.out` / `power4.out` for entrances
- Prefer `power2.inOut` for state-to-state moves
- Use `ease: "none"` on **scrubbed** scroll tweens (required for 1:1 feel)
- Custom curves via CustomEase when needed (register the plugin)
- Do **not** use `back.out`, `bounce.*`, or `elastic.*` for product UI or default marketing motion. Overshoot belongs to `web-motion-ui` gesture springs only when momentum earned it.

`gsap.defaults({ duration, ease })` sets project-wide tween defaults. Prefer timeline `defaults` for a sequence.

## Timelines

```js
const tl = gsap.timeline({ defaults: { duration: 0.6, ease: "power3.out" } });
tl.to(".a", { x: 100 })
  .to(".b", { y: 50 }, "+=0.5")
  .to(".c", { autoAlpha: 0 }, "<"); // align to previous start
```

**Position parameter** (third argument):

- Absolute: `1`
- Relative: `"+=0.5"`, `"-=0.2"`
- Labels: `"intro"`, `"intro+=0.3"`
- Placement: `"<"` (prev start), `">"` (prev end), `"<0.2"`

Labels: `tl.addLabel("intro", 0)`, `tl.play("outro")`, `tl.tweenFromTo("intro", "outro")`.

Nest timelines with `master.add(child, 0)`. Control: `play` / `pause` / `reverse` / `restart` / `progress` / `time` / `kill`.

**Do not** chain with `delay` when a timeline can sequence. **Do not** put ScrollTrigger on child tweens inside a timeline; put it on the timeline (or a top-level tween).

## Accessibility: `gsap.matchMedia()`

```js
const mm = gsap.matchMedia();
mm.add(
  {
    isDesktop: "(min-width: 800px)",
    reduceMotion: "(prefers-reduced-motion: reduce)",
  },
  (context) => {
    const { isDesktop, reduceMotion } = context.conditions;
    if (reduceMotion) {
      gsap.set(".box", { clearProps: "all" }); // or set final state, no travel
      return;
    }
    gsap.to(".box", { rotation: isDesktop ? 360 : 180, duration: 2 });
  }
);
// on unmount: mm.revert();
```

**[merged]** Prefer tiered reduced motion: keep opacity/colour that carries meaning; drop large travel, parallax, scrub video, and smooth-scroll libraries. Do not use a global `* { animation-duration: 0.01ms }` kill switch (breaks loaders; see `web-design-references` accessibility §7 / `web-motion-performance`).

Do not nest `gsap.context()` inside matchMedia handlers; matchMedia already creates a context. Use `mm.revert()` on teardown. `gsap.matchMediaRefresh()` re-runs matching handlers after a preference toggle.

## Best practices

- Prefer timelines for multi-step sequences
- Prefer transform aliases + `autoAlpha`
- Store return values when you need playback control
- Scope selectors with `gsap.utils.selector(root)` in components
- Kill / `context.revert()` on route leave

## Do not

- Animate layout properties when transforms suffice
- Use bounce/elastic/back easings as defaults
- Forget reduced-motion branches
- Rely on undocumented ease names
