# Design systems, stack and libraries

Merged from `design-taste-frontend` Sections 2-3 and Appendices A-C (Leonxlnx/taste-skill, MIT). Load when choosing a foundation for greenfield work, or when the brief reads as an established design system.

**[merged] Precedence:** the project's existing framework, component library, icon set and fonts always win (`craft.md` Step 0). The stack defaults below apply only to greenfield work, after asking (craft.md defaults to Astro for brand briefs).

---

## 1. When the brief reads as a real design system

Use the **official** package. Don't hand-recreate its CSS, and don't import its tokens then override most of them. One system per project; never mix (no Fluent with Carbon, no shadcn inside Material 3).

| Brief reads as | Use | Why |
|---|---|---|
| Microsoft / enterprise SaaS | `@fluentui/react-components` or `@fluentui/web-components` | Official Fluent, accessibility done |
| Google-ish, Material-flavored | `@material/web` + Material 3 tokens | Official, themeable |
| IBM-style enterprise analytics | `@carbon/react` + `@carbon/styles` | Mature data-density patterns |
| Shopify app surfaces | Polaris web components / Polaris React | Required in Shopify admin |
| Atlassian / Jira-style | `@atlaskit/*` + `@atlaskit/tokens` | Official |
| GitHub-style devtool / community | `@primer/css`, `@primer/react-brand` for marketing | Official Primer |
| UK public sector | `govuk-frontend` | Expected by regulation |
| US public sector / trust-first | `uswds` | Same |
| Fast local-business MVP | Bootstrap 5.3 | Boring, fast, works |
| Accessible React foundation | `@radix-ui/themes` | Primitives + theme |
| SaaS where you own the components | shadcn/ui | Own the code; never ship its default look |
| Tailwind-based indie / small team | Tailwind v4 utilities | Default for small builds |

## 2. When the brief is an aesthetic, not a system

No official package exists. Build with native CSS (plus the project's utility framework). Be honest in comments about what is inspiration.

| Aesthetic | Honest implementation |
|---|---|
| Glassmorphism / frosted glass | `backdrop-filter`, layered borders, highlight overlays, solid fallback under `prefers-reduced-transparency` |
| Bento | CSS Grid with mixed cell sizes |
| Brutalism | Native CSS, raw borders, monospace where it fits the brand |
| Editorial / magazine | Serif type, asymmetric grid, generous whitespace |
| Dark tech | Mono + one accent, terminal motifs (only if the brand is technical) |
| Aurora / mesh gradients | SVG or layered radial gradients |
| Kinetic typography | CSS animations, scroll-driven animations, GSAP for pinning |
| Apple Liquid Glass | Apple platforms only. There is no official web CSS. Web versions are approximations; label them so (Section 6) |

---

## 3. Greenfield stack defaults

Only when there is no existing project and the user has no preference:
* **Content-led brand site:** Astro (craft.md default).
* **App-like or heavy interactivity:** the framework the user prefers; otherwise Next.js / SvelteKit / Nuxt.
* **Styling:** the project's choice. If Tailwind v4: use `@tailwindcss/postcss` or the Vite plugin, not the old `tailwindcss` PostCSS plugin. Check v3 vs v4 before editing config.
* **Animation:** CSS first. Motion (`motion` / `motion/react`) for UI state motion in React; GSAP + ScrollTrigger for pinning, scrubbing and timelines. Never both on the same element tree.
* **Fonts:** self-host with `@font-face` + `font-display: swap`, or the framework's font tooling (`next/font`, Astro font integration). Avoid render-blocking third-party font `<link>`s in production.

### React-specific rules (when React is the stack)
* Server Components by default; anything using motion, scroll listeners or pointer physics is an isolated client leaf (`'use client'`).
* Never track continuous values (pointer position, scroll progress, magnetic hover) in `useState`; use motion values (`useMotionValue`, `useTransform`, `useScroll`) or refs.
* Every `useEffect` animation has a cleanup (`gsap.context(...).revert()`).

### Dependency verification (mandatory)
Before importing any library, check the dependency file. If missing, state the install command first. Never assume a package exists.

---

## 4. Icons

* **[merged]** Use the project's existing icon set. Don't introduce a second one.
* Greenfield preference order: Phosphor, Hugeicons, Radix Icons, Tabler. Lucide only if the project already uses it or the user asks.
* Prefer lighter, precise strokes for premium brand pages; standardize one stroke width (e.g. 1.5) globally.
* Never hand-draw icon paths. If a glyph is missing, compose from the same library or add one.
* Emoji: none in UI by default; only for an explicitly playful / chat-native brief, sparingly.

---

## 5. Install commands

```bash
npm install @material/web                                  # Material 3
npm install @fluentui/react-components                     # Fluent UI React v9
npm install @fluentui/web-components @fluentui/tokens      # Fluent web components
npm install @carbon/react @carbon/styles                   # IBM Carbon
npm install @radix-ui/themes                               # Radix Themes
npx shadcn@latest init && npx shadcn@latest add button card input   # shadcn/ui
npm install --save @primer/css                             # Primer CSS
npm install @primer/react-brand                            # Primer Brand (marketing)
npm install govuk-frontend                                 # GOV.UK
npm install uswds                                          # USWDS
yarn add @atlaskit/css-reset @atlaskit/tokens @atlaskit/button   # Atlassian
npm install bootstrap                                      # Bootstrap 5.3
# Shopify Polaris (apps only): add to <head>
#   <meta name="shopify-api-key" content="%SHOPIFY_API_KEY%" />
#   <script src="https://cdn.shopify.com/shopifycloud/polaris.js"></script>
```

### Canonical docs (read before reinventing)
* Material Web: https://material-web.dev/theming/material-theming/ · https://m3.material.io/develop/web
* Fluent: https://fluent2.microsoft.design/get-started/develop · https://learn.microsoft.com/en-us/fluent-ui/web-components/
* Carbon: https://carbondesignsystem.com/
* Polaris: https://shopify.dev/docs/api/app-home/web-components
* Atlassian: https://atlassian.design/get-started/develop · https://atlassian.design/tokens/design-tokens
* Primer: https://primer.style/ · https://github.com/primer/brand
* GOV.UK: https://design-system.service.gov.uk/
* USWDS: https://designsystem.digital.gov/documentation/developers/
* Bootstrap: https://getbootstrap.com/docs/5.3/layout/grid/
* Tailwind: https://tailwindcss.com/docs/dark-mode · https://tailwindcss.com/blog/tailwindcss-v4
* Radix: https://www.radix-ui.com/themes/docs/components/theme
* shadcn/ui: https://ui.shadcn.com/docs
* MDN: [backdrop-filter](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/backdrop-filter) · [prefers-color-scheme](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@media/prefers-color-scheme) · [prefers-reduced-motion](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@media/prefers-reduced-motion) · [Grid](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Grid_layout) · [Scroll-driven animations](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Scroll-driven_animations)
* Apple (platforms only): [Materials HIG](https://developer.apple.com/design/human-interface-guidelines/materials) · [Liquid Glass](https://developer.apple.com/documentation/TechnologyOverviews/liquid-glass) · [Adopting Liquid Glass](https://developer.apple.com/documentation/TechnologyOverviews/adopting-liquid-glass)

---

## 6. Liquid Glass on the web: honest approximation

Apple documents Liquid Glass for Apple platforms only. There is no Apple `liquid-glass.css`. A web version is frosted-glass approximation; label it so in comments. Use it on navigation-layer elements (nav pill, floating controls, overlays on media), never on content.

```css
/* Web approximation of Apple Liquid Glass. Not an Apple-issued material. */
.glass-approx {
  position: relative;
  isolation: isolate;
  overflow: hidden;
  border-radius: 999px;
  border: 1px solid rgb(255 255 255 / .32);
  background:
    linear-gradient(135deg, rgb(255 255 255 / .30), rgb(255 255 255 / .08)),
    rgb(255 255 255 / .12);
  backdrop-filter: blur(24px) saturate(180%) contrast(1.05);
  -webkit-backdrop-filter: blur(24px) saturate(180%) contrast(1.05);
  box-shadow:
    inset 0 1px 0 rgb(255 255 255 / .48),
    inset 0 -1px 0 rgb(255 255 255 / .12),
    0 18px 60px rgb(0 0 0 / .18);
}
.glass-approx::before {
  content: "";
  position: absolute;
  inset: 0;
  z-index: -1;
  border-radius: inherit;
  background:
    radial-gradient(circle at 20% 0%, rgb(255 255 255 / .55), transparent 34%),
    linear-gradient(90deg, rgb(255 255 255 / .18), transparent 42%, rgb(255 255 255 / .14));
  pointer-events: none;
}
.glass-approx::after {
  content: "";
  position: absolute;
  inset: 1px;
  border-radius: inherit;
  border: 1px solid rgb(255 255 255 / .14);
  pointer-events: none;
}
@media (prefers-color-scheme: dark) {
  .glass-approx {
    border-color: rgb(255 255 255 / .18);
    background:
      linear-gradient(135deg, rgb(255 255 255 / .16), rgb(255 255 255 / .04)),
      rgb(15 23 42 / .42);
    box-shadow: inset 0 1px 0 rgb(255 255 255 / .22), 0 18px 60px rgb(0 0 0 / .42);
  }
}
@media (prefers-reduced-transparency: reduce) {
  .glass-approx {
    background: rgb(255 255 255 / .96);
    backdrop-filter: none;
    -webkit-backdrop-filter: none;
  }
}
```

`prefers-reduced-transparency` has uneven browser support; test it, and make sure text contrast holds even with no blur.
