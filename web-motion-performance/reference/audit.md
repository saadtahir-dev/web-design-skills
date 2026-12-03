# Motion performance and a11y audit

Merged from `accessible-animation` audit checklist, `60fps-animation` profiling walkthrough, and verify loops (iart-ai/web-animation-skills, MIT), plus GSAP cleanup checks. Standalone seek-shot / contact-sheet demo contracts from the sources are **not** required here (helpers were not in the installed trees; same cut as `web-motion-ui`). Changes marked **[merged]** / **[added]**.

## 1. Tier classification checklist

For each animation in the codebase, ask in order:

1. Essential to meaning (progress bar, diagram step, loading)? → **Tier 3**, keep (shorten if >300ms).
2. Large area moves, scales, spins, or implies depth/self-motion (parallax, zoom hero, full-bleed slide)? → **Tier 1**, remove under `reduce`.
3. Small entrance with displacement (pop-in, short slide-up)? → **Tier 2**, replace displacement with ≤200ms opacity fade.
4. Only opacity / color / focus? → **Tier 3**, keep.
5. Auto-plays >5s (carousel, marquee, looping video bg)? → Add a **pause control** (WCAG 2.2.2) on top of any tier handling.
6. Driven by `window` scroll listeners or layout props (`top`/`left`/`width`/`height`)? → Rewrite per `compositor.md` / `web-motion-scroll`; flag as fail.

Record findings as a table:

| Selector / feature | Engine | Tier | Under reduce | Perf note | Verdict |
|---|---|---|---|---|---|
| `.hero-parallax` | GSAP ST | 1 | removed | scrub OK | fix |
| `.card-enter` | CSS | 2 | fade 150ms | transform | pass |
| `.spinner` | CSS | 3 | kept | — | pass |

## 2. Profiling: prove compositor-only

1. DevTools → **Performance**. Record while the animation runs.
2. During animated frames:
   - Purple **Layout** or green **Paint** on every frame → still hitting layout/paint; find the property (`compositor.md` cheat sheet).
   - Only **Composite Layers** / GPU work → success for transform/opacity motion.
3. **Rendering** tab:
   - **Paint flashing** — green flashes are repaints; good transform/opacity flashes nothing.
   - **Layer borders** — watch for too many layers from `will-change` overuse.
   - **Frame Rendering Stats / FPS** — stable 60/120; drops mean an expensive property slipped back in.
4. **Layers** panel — layer count and memory; excess means promote less.

GSAP-specific: confirm off-route tweens are killed; `ScrollTrigger` count matches visible sections; no duplicate refreshes on resize.

## 3. Reduced-motion verification

Test both paths (normal and reduce), mid-animation:

| Check | Pass when |
|---|---|
| Tier 1 gone | No parallax, large slides, spins, scroll-hijack |
| Tier 2 softened | Short fade, no teleport, ≤200ms |
| Tier 3 alive | Focus rings, loaders, color/opacity feedback still work |
| No global nuke | No `* { animation-duration: 0.01ms !important }` in shipped CSS |
| Live toggle | OS/DevTools preference change updates without reload (`change` listener or `gsap.matchMedia`) |
| 2.2.2 | >5s auto-motion has a visible pause control |

How to emulate:

- macOS: System Settings > Accessibility > Display > Reduce motion.
- Windows 11: Settings > Accessibility > Visual effects > Animation effects off.
- Chrome DevTools: Rendering > Emulate CSS media feature `prefers-reduced-motion`.
- Playwright (optional): `--reduced-motion=reduce` for screenshots.

**[merged]** Prefer intentional CSS overrides + JS `matchMedia` over forcing `?reduce=1` harnesses. A query-param harness is fine for demos; production must follow the real media query.

## 4. Perf / a11y pass checklist

- [ ] Only `transform` / `opacity` (plus allowed premium materials when smooth) animate per frame.
- [ ] No per-frame Layout/Paint in Performance for the motion under test.
- [ ] Holds ~60fps on a mid-tier device or throttled CPU.
- [ ] `will-change` JIT and removed when idle; no blanket promotion.
- [ ] No `window` scroll listeners for animation.
- [ ] GSAP: stagger/`quickTo` where appropriate; cleanup on unmount; debounced refresh.
- [ ] Tiered reduced motion on every non-essential effect; loaders and focus survive.
- [ ] Marquees/carousels >5s have pause; reduced users get them paused by default.
- [ ] Easing intentional (ease-out family for UI; `ease: "none"` only for scrub-linked progress).
- [ ] Durations sane (UI usually ≤300ms; Tier 2 reduced fades ≤200ms).

## 5. Diff review one-liner

When reviewing a PR that touches motion: check property cost, reduced-motion tier, cleanup, and no global kill switch. Deeper UI recipe review stays in `web-motion-ui/reference/review.md`.
