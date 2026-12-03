# Trend lexicon (2024-2025) with verdicts

From `modern-web-design` `references/design_trends_2024.md` and its SKILL.md (freshtechbro/claudedesignskills, MIT). The source is dated 2024; treat it as vocabulary, not instructions. Each entry now carries a **verdict** against `web-design` and the other merged skills. **[merged]**

Verdicts: **Use** (fine with normal care), **Conditional** (only with the stated condition), **Avoid** (banned or harmful by default), **Elsewhere** (covered by another skill).

## Visual

| Trend | What it is | Verdict |
|---|---|---|
| Bold minimalism | Large type, ample space, 2-5 colors, one bold accent | **Use.** Source's font list (Inter, Space Grotesk, Sora) and 8-10rem headlines replaced by `brand.md` fonts and the 6rem display ceiling. Style details: `web-design-styles` minimalist. |
| Kinetic typography | Variable-font weight/width animation, split-text staggers, scroll-linked text | **Conditional:** one typographic moment, motivated; reduced-motion fallback. Implementation: `web-motion-ui`-6 skills. |
| Glassmorphism 2.0 | Frosted panels, better contrast | **Elsewhere:** `web-design-styles` `glass.md` (nav, overlays, controls over media; never content). |
| Gradient mesh backgrounds | Layered radial gradients, animated | **Conditional:** brand colors only. The source's example palette (`#667eea` → `#764ba2`, pink/violet mesh) is the AI purple default, banned. Its animation (`background-size: 400%` + `background-position` loop) repaints every frame; use a transform-animated layer or a static mesh. |
| Neumorphism | Soft extruded surfaces | **Avoid:** low contrast by nature; the source itself calls it declining. |
| Dark mode as default | Dark first, light as override | **Avoid as a default.** Theme comes from the scene sentence (`web-design`). Token pattern: `tokens.md` Section 3. |
| Asymmetric layouts | Split screens, overlaps, off-grid placement | **Use,** gated by `DESIGN_VARIANCE` and a declared mobile collapse (`taste-rules.md`). |
| Oversized typography | 100-300px headlines | **Conditional:** ≤ 6rem in general; above it only in `web-design-styles` brutalism for ≤ 3-word graphics. |
| Broken grid | Overlaps, off-grid, diagonal, z-layering | **Use** with intent; subgrid is a good tool. Mobile collapse mandatory. |

## Interaction

| Trend | Verdict |
|---|---|
| Micro-interactions everywhere | **Conditional:** feedback on user actions, yes; the same hover/entrance on everything is the uniform-reflex tell. Source values (hover scale 1.05-1.1, press 0.95, spring overshoot) are louder than `web-design`'s (press 0.98, ease-out). Catalog: `web-motion-ui`. |
| Scroll-driven storytelling | **Conditional:** motivated, native scroll preserved, reduced-motion fallback. Pinning/scrub: GSAP skills (`web-motion-scroll`). |
| Custom cursors (dot followers, "View/Drag" cursors, blend-mode cursors) | **Avoid by default** (`taste-rules.md`: no custom mouse cursors). If a brief insists: pointer devices only, keep the native cursor, honor reduced motion. The source's cursor code runs an endless `requestAnimationFrame` loop even when idle. |
| Scroll indicator in the hero | **Avoid:** `taste-rules.md` bans scroll cues. |
| Animated count-up stats | **Avoid by default:** the hero-metric template. If numbers matter, show them still. |
| 3D and WebGL | **Conditional:** lazy-load below the fold, placeholder first. `web-3d`. |
| Voice and conversational UI | **Conditional:** never voice-only; text fallback. |
| Page transitions | **Use** the View Transitions API first (progressive enhancement; native in Astro); Barba.js / Motion as alternatives. `web-motion-libraries`. |
| Reading progress bars | **Use** on long-form articles only. |

## Technical and content

| Trend | Verdict |
|---|---|
| Performance-first design | **Use.** Note: FID was replaced by INP as a Core Web Vital in March 2024 (`performance.md`). |
| Component-driven design systems | **Use** (`tokens.md`, `web-design` `extract`). |
| AI personalization (adaptive layouts, recommendations) | **Conditional:** no layout shift, default experience first, privacy law compliance, transparent data use. Rarely relevant to a marketing site. |
| PWAs | **Conditional:** for app-like products. |
| AI-generated visuals | **Conditional:** disclose where required, check licensing and bias, review every image. Image flow: `web-design` `codex.md` and `web-design-mockups`. |
| Variable fonts | **Use** when the chosen font has a variable version. Source's examples (Inter, Space Grotesk, Fraunces, Outfit) are on the reflex-reject list. |
| Single-page sites | **Conditional:** real headings and anchors, deep links, back-button behavior. |
| Web3 patterns, spatial computing | Niche; only when the product is that. |

## Color trend names (source)

High-contrast duotone (black + one bright accent), muted earth tones (terracotta, sage, beige), neon gradients, monochrome + accent. **Verdict:** all four are on `web-design`'s calibration list of current AI defaults in some form (near-black + acid accent; warm clay; neon; restrained). Use as names, then choose by scene sentence and color strategy.

## Anti-trends (source list, kept)

Carousels (low engagement, poor accessibility) · auto-playing video · hamburger-only navigation on desktop · generic stock photos · neumorphism · long scroll-jacking animations · heavy parallax (motion sickness) · chatbots as first contact · cookie banners that block content · infinite scroll without pagination.

## Where to look for current work

Awwwards, CSS Design Awards, The FWA; Webflow's design report; official design systems (Material 3, Fluent 2, Polaris, Carbon; see `web-design` `design-systems.md`); and `library/design-md` here.
