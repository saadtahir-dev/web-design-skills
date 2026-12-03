# Magic UI + React Bits (React-only)

From `animated-component-libraries` (freshtechbro). Copy-paste animated React components. Accelerate marketing UIs; still subject to `web-design` bans.

## Libraries

| | Magic UI | React Bits |
|---|---|---|
| Stack | Tailwind + Motion + shadcn CLI | Minimal deps; some OGL/WebGL |
| Install | `npx shadcn@latest add https://magicui.design/r/...` or copy | Copy from reactbits.dev |
| Strength | Beams, patterns, shimmer, marquee, cards | Text reveals, dock, CountUp, particles |

Requires `cn()` (`clsx` + `tailwind-merge`) for Magic UI. Motion package: `motion` (or `framer-motion`).

## When

Landing sections, dashboards, and interactive bits **after** the Design Read. Do not stack five heavy effects in the first viewport (`web-design` hero budget / anti-slop).

## Hard gates vs web-design **[merged]**

| Component habit | Rule |
|---|---|
| Infinite marquee | Max **one** per page; pause on hover; reduced-motion → static row |
| CountUp / oversized metrics | Only with **real** data; no fake KPI strips |
| Particles / Plasma / Aurora / WebGL bg | Prefer `web-3d` lightweight or none; one decorative layer max; kill on mobile / reduced motion |
| Dock / magnet / hover scale | Hover scale ≤ 1.03 UI; no custom cursors |
| BlurText word-stagger every section | One group only; not uniform entrance reflex |
| Neon / purple glow defaults | Only with brand reason (`taste-rules` AI tells) |
| Glass cards | Only per `web-design-styles` `glass.md` |

## Patterns worth keeping

- **ShimmerButton / BorderBeam:** CTA emphasis when brand supports motion chrome.
- **GridPattern / AnimatedGridPattern:** masked backgrounds; lower `numSquares` on mobile.
- **BlurText:** hero or one feature headline; honor reduced motion (`delay: 0`, no blur).
- **CountUp:** real stats, once in view.
- **Marquee:** logo strip or testimonials; one instance.

## Performance

Lazy-load heavy components. Cap particles on low `hardwareConcurrency` / mobile. Prefer CSS mask over heavy clipping. Progressive enhancement: static pattern → animated → WebGL.

## Pitfalls

Missing Motion / `cn` / Tailwind content paths. Marquee CSS keyframes must exist in `globals.css` after manual install. Z-index: patterns behind content. Type props by extending native element props.
