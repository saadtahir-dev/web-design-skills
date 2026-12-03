# Performance reference

From `modern-web-design` `references/performance_checklist.md` and SKILL.md "Performance Optimization" (freshtechbro/claudedesignskills, MIT). Corrected and trimmed against `web-design` `optimize.md`. Animation performance (60fps, `will-change`, compositing) belongs to the `web-motion-performance` skill. Corrections marked **[merged]**.

## 1. Targets

| Metric | Good | Notes |
|---|---|---|
| LCP (Largest Contentful Paint) | < 2.5s | Core Web Vital |
| INP (Interaction to Next Paint) | < 200ms | Core Web Vital. **[merged]** Replaced FID in March 2024; FID targets in the source are dropped. |
| CLS (Cumulative Layout Shift) | < 0.1 | Core Web Vital |
| FCP (First Contentful Paint) | < 1.8s | Diagnostic |
| TTFB | < 0.8s | Diagnostic (static/CDN sites should be far lower) |
| TBT (Total Blocking Time, lab) | < 200ms | Lab proxy for INP |

Measure at the 75th percentile of real users (field data) when available; Lighthouse is lab data.

## 2. LCP

- [ ] The LCP image is **not** lazy-loaded; give it `fetchpriority="high"` and correct `sizes`.
- [ ] Preload it only if it isn't discoverable in the HTML (for example a CSS background).
- [ ] Modern formats (AVIF, WebP) and right-sized files; compress (aim well under ~200KB for a hero).
- [ ] No render-blocking CSS or JS before it; inline critical CSS only if the framework doesn't already.
- [ ] Fast server response: static hosting / CDN, Brotli or gzip.

```html
<picture>
  <source srcset="hero.avif" type="image/avif">
  <source srcset="hero.webp" type="image/webp">
  <img src="hero.jpg" alt="..." width="1600" height="900" fetchpriority="high" decoding="async">
</picture>
```

## 3. INP

- [ ] Break long tasks (> 50ms); yield to the main thread between chunks.
- [ ] Do the minimum in event handlers; defer non-urgent work.
- [ ] Heavy computation in a Web Worker.
- [ ] Code-split; load interaction code when needed.
- [ ] Passive listeners for touch/wheel; no scroll listeners for animation (`web-design`).

```js
// Yield to the main thread (scheduler.yield where supported)
const yieldToMain = () =>
  globalThis.scheduler?.yield ? scheduler.yield() : new Promise(r => setTimeout(r, 0));

async function processAll(items) {
  for (let i = 0; i < items.length; i++) {
    process(items[i]);
    if (i % 50 === 0) await yieldToMain();
  }
}
```

## 4. CLS

- [ ] `width` and `height` attributes on every `img`, `video`, `iframe`; browsers derive the aspect ratio from them. **[merged]** The source's `aspect-ratio: attr(width) / attr(height)` is not valid CSS; use the attributes, or a literal `aspect-ratio: 16 / 9` in CSS.
- [ ] Reserve space for embeds, ads, consent banners.
- [ ] Don't insert content above existing content after load.
- [ ] Fonts: `font-display: swap` or `optional`, matched fallback metrics (`size-adjust`, `ascent-override`) to limit reflow.
- [ ] Animate with `transform`, not position or size.

## 5. Images

| Content | Format order |
|---|---|
| Photos | AVIF → WebP → JPEG |
| Logos, icons, illustrations | SVG → WebP → PNG |
| Short animations | video (MP4/WebM) or animated WebP, not GIF |

```html
<img src="card-800.jpg"
     srcset="card-400.jpg 400w, card-800.jpg 800w, card-1200.jpg 1200w"
     sizes="(max-width: 640px) 100vw, (max-width: 1024px) 50vw, 33vw"
     width="1200" height="800" loading="lazy" decoding="async" alt="...">
```

- Native `loading="lazy"` below the fold. IntersectionObserver lazy-loading only for special cases.
- Tools: the framework's image pipeline first (Astro `<Image>`/`<Picture>`, Next `<Image>`); otherwise Sharp, Squoosh, ImageOptim.

```js
// Sharp (Node)
import sharp from 'sharp';
await sharp('in.jpg').resize(1600).avif({ quality: 60 }).toFile('out.avif');
await sharp('in.jpg').resize(1600).webp({ quality: 78 }).toFile('out.webp');
```

## 6. Fonts

- Self-host WOFF2; `font-display: swap` (or `optional` for non-critical faces).
- Preload only the one or two files used above the fold (`crossorigin` is required on font preloads).
- Prefer a variable font when 3+ weights are needed.
- Subset to the scripts you use:

```bash
pip install fonttools brotli
pyftsubset Font.ttf --output-file=Font-latin.woff2 --flavor=woff2 \
  --layout-features='*' --unicodes='U+0000-00FF,U+0131,U+0152-0153,U+02BB-02BC,U+02C6,U+02DA,U+02DC,U+2000-206F,U+2074,U+20AC,U+2122,U+2191,U+2193,U+2212,U+2215,U+FEFF,U+FFFD'
```

- A system font stack is the fastest option when the brand allows it: `system-ui, -apple-system, "Segoe UI", Roboto, sans-serif`.

## 7. JavaScript and CSS

- Route- and component-level code splitting (`import()`); ship islands, not a whole SPA, on content sites (Astro default).
- Named imports from ES-module packages so tree shaking works (`lodash-es`, not `lodash`).
- Inspect bundles: `rollup-plugin-visualizer` (Vite/Astro), `webpack-bundle-analyzer`.
- Remove unused CSS (framework scoping, PurgeCSS for legacy CSS).
- `content-visibility: auto` with `contain-intrinsic-size` for long below-the-fold sections; `contain: layout paint` for isolated widgets.
- Scripts: `defer` (or `type="module"`); `async` only for independent scripts.

## 8. Loading and caching

```html
<link rel="preconnect" href="https://cdn.example.com" crossorigin>
<link rel="dns-prefetch" href="https://analytics.example.com">
<link rel="prefetch" href="/next-page/">
```

Consider the Speculation Rules API for likely next navigations where supported.

```
Hashed static assets:  Cache-Control: public, max-age=31536000, immutable
HTML:                  Cache-Control: no-cache
```

Service-worker caching (Workbox) only for app-like sites that need offline support; it adds update complexity.

## 9. 3D and WebGL (summary)

Lazy-load scenes when near the viewport, show a placeholder first, start with low-poly assets, compress textures (KTX2 / Basis), use instancing and LOD, keep draw calls low. Details: the `web-3d` skill (`optimize.md`).

## 10. Monitoring

```js
// web-vitals v4+ API. [merged] The source's getCLS/getFID/... functions were removed in v4.
import { onLCP, onINP, onCLS, onFCP, onTTFB } from 'web-vitals';

function send(metric) {
  navigator.sendBeacon('/analytics', JSON.stringify({ name: metric.name, value: metric.value, id: metric.id }));
}
onLCP(send); onINP(send); onCLS(send); onFCP(send); onTTFB(send);
```

**Lighthouse CI budget:**

```json
{
  "ci": {
    "collect": { "numberOfRuns": 3 },
    "assert": {
      "assertions": {
        "first-contentful-paint": ["error", { "maxNumericValue": 1800 }],
        "largest-contentful-paint": ["error", { "maxNumericValue": 2500 }],
        "cumulative-layout-shift": ["error", { "maxNumericValue": 0.1 }],
        "total-blocking-time": ["error", { "maxNumericValue": 200 }]
      }
    }
  }
}
```

DevTools Performance panel: record an interaction, look for long tasks (> 50ms), forced synchronous layouts and layout shifts.

## 11. Quick wins

- [ ] Compression on (Brotli / gzip), HTTP/2+
- [ ] Image dimensions set; below-fold images lazy; LCP image prioritized
- [ ] Modern image formats
- [ ] Non-critical JS deferred; bundles split
- [ ] Fonts self-hosted, subset, `font-display` set
- [ ] Unused CSS / JS removed
- [ ] Monitoring in place (web-vitals or the host's analytics)
