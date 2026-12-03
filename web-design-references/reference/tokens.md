# Design tokens: structure and starter scales

From `modern-web-design` (freshtechbro/claudedesignskills, MIT), sections "Design System Architecture", "Bold Minimalism" and "Dark Mode as Default". Corrected to match `web-design`; changes marked **[merged]**.

Tokens are where a chosen direction becomes code. Values below are **structure and starting scales**, not a palette: colors come from `web-design` (color strategy, scene sentence, OKLCH) or a chosen theme.

## 1. Layers

```
Foundations   color · type · space · radius · shadow/elevation · motion · z-index
Components    button · input · card · nav · dialog ...  (use foundation tokens only)
Patterns      navigation · forms · motion patterns
```

Name tokens by role, not value: `--color-surface`, `--color-ink`, `--color-accent`, not `--blue-500` in components. **[merged]** `web-design` flags value-named neutrals such as `--cream`, `--paper`, `--sand` as tells.

## 2. Starter tokens

```css
:root {
  /* Color: roles in OKLCH. Values come from the chosen direction. */
  --color-surface: oklch(99% 0.004 var(--brand-hue));
  --color-surface-raised: oklch(97% 0.006 var(--brand-hue));
  --color-ink: oklch(22% 0.01 var(--brand-hue));
  --color-ink-muted: oklch(45% 0.01 var(--brand-hue));   /* check ≥ 4.5:1 on surface */
  --color-accent: oklch(55% 0.18 var(--brand-hue));
  --color-focus: var(--color-accent);

  /* Type: fluid scale, ≥ 1.25 ratio between steps (web-design) */
  --font-size-xs:  clamp(0.75rem, 0.7rem + 0.25vw, 0.875rem);
  --font-size-sm:  clamp(0.875rem, 0.8rem + 0.375vw, 1rem);
  --font-size-base: clamp(1rem, 0.9rem + 0.5vw, 1.25rem);
  --font-size-lg:  clamp(1.25rem, 1.1rem + 0.75vw, 1.75rem);
  --font-size-xl:  clamp(1.75rem, 1.5rem + 1.25vw, 2.5rem);
  --font-size-2xl: clamp(2.5rem, 2rem + 2.5vw, 4rem);
  --font-size-3xl: clamp(3.5rem, 2.5rem + 5vw, 6rem);   /* web-design display ceiling: 6rem */

  /* Space: fluid scale */
  --space-2xs: clamp(0.25rem, 0.2rem + 0.25vw, 0.375rem);
  --space-xs:  clamp(0.5rem, 0.4rem + 0.5vw, 0.75rem);
  --space-sm:  clamp(0.75rem, 0.6rem + 0.75vw, 1.125rem);
  --space-md:  clamp(1rem, 0.8rem + 1vw, 1.5rem);
  --space-lg:  clamp(1.5rem, 1.2rem + 1.5vw, 2.25rem);
  --space-xl:  clamp(2rem, 1.6rem + 2vw, 3rem);
  --space-2xl: clamp(3rem, 2.4rem + 3vw, 4.5rem);
  --space-section: clamp(4rem, 3rem + 6vw, 8rem);

  /* Elevation: tinted toward the surface hue, not pure black (web-design) */
  --shadow-1: 0 1px 3px oklch(25% 0.02 var(--brand-hue) / 0.10);
  --shadow-2: 0 4px 8px oklch(25% 0.02 var(--brand-hue) / 0.12);
  --shadow-3: 0 8px 16px oklch(25% 0.02 var(--brand-hue) / 0.14);

  /* Motion */
  --duration-fast: 150ms;
  --duration-normal: 250ms;
  --duration-slow: 400ms;
  --ease-out: cubic-bezier(0.16, 1, 0.3, 1);        /* default for UI (expo-out) */
  --ease-out-quart: cubic-bezier(0.25, 1, 0.5, 1);
  --ease-in-out: cubic-bezier(0.65, 0, 0.35, 1);    /* on-screen movement A to B */

  /* Z-index: semantic scale (web-design) */
  --z-dropdown: 100;
  --z-sticky: 200;
  --z-modal-backdrop: 300;
  --z-modal: 400;
  --z-toast: 500;
  --z-tooltip: 600;
}
```

**[merged] Changes from the source:**
- Removed `--ease-spring: cubic-bezier(0.34, 1.56, 0.64, 1)`: an overshoot curve, banned by `web-design` ("no bounce, no elastic"). Real springs belong to gesture-driven motion (`web-motion-ui`).
- Source accent `oklch(65% 0.25 30)` "coral" and primary `oklch(50% 0.2 250)` "blue" removed: a fixed palette in a token template becomes everyone's palette.
- Source comment "minimum 7:1 for text" corrected: WCAG AA is 4.5:1 (body) and 3:1 (large); 7:1 is the optional AAA target (`accessibility.md`).
- Elevation shadows tinted instead of pure black.
- Added `--font-size-3xl` cap note, `--space-section` and the z-index scale.

## 3. Themes (light / dark)

Only when the brief needs both themes (`web-design`: theme comes from the scene sentence; design and test both if you ship both).

```css
:root { color-scheme: light dark; }

/* Light (or whichever theme the scene sentence picked as primary) */
:root {
  --color-surface: oklch(99% 0.004 var(--brand-hue));
  --color-ink: oklch(22% 0.01 var(--brand-hue));
}
@media (prefers-color-scheme: dark) {
  :root:not([data-theme="light"]) {
    --color-surface: oklch(18% 0.01 var(--brand-hue));
    --color-ink: oklch(93% 0.006 var(--brand-hue));
  }
}
/* Manual override, if the site offers one */
[data-theme="light"] { color-scheme: light; }
[data-theme="dark"] {
  color-scheme: dark;
  --color-surface: oklch(18% 0.01 var(--brand-hue));
  --color-ink: oklch(93% 0.006 var(--brand-hue));
}
```

Dark-theme adjustments: lower chroma of vivid accents slightly (10-20%), raise line-height of light-on-dark body text by 0.05-0.1, re-check every contrast pair, keep the brand color recognizable.

**[merged]** The source's "dark mode as default" trend is not a default here.

## 4. Components

Build components from tokens only. Atomic layering (atoms → molecules → organisms → templates → pages, Brad Frost) is a useful way to organize them; it is not required. `web-design` `extract` pulls tokens and components out of an existing codebase.
