# Premium techniques and pattern vocabulary

Merged from `high-end-visual-design` (soft-skill), the "Upgrade Techniques" of `redesign-existing-projects`, and the reference vocabulary of `design-taste-frontend` (all Leonxlnx/taste-skill, MIT).

**Everything here is an option, not a default.** The source skill made several of these mandatory (double-bezel on every card, eyebrow on every heading, glass nav, fade-up on every element). Those mandates conflict with SKILL.md's absolute bans and with the "no uniform reflex" motion rule, so they were demoted to options **[merged]**. Pick at most one or two signature techniques per page and spend the boldness there (SKILL.md: "spend your boldness in one place").

---

## 1. Vibe and layout archetypes (inspiration, not a dice roll)

Use these to widen the option space during `shape`, not to pick at random. The scene sentence and anchor references still decide.

### Vibe / texture
1. **Ethereal glass** (SaaS, AI, tech): near-black base, subtle radial light in the background, translucent panels with hairline white borders, wide geometric grotesk type. Watch for: the "dark + one acid accent" AI cluster; glass only on fixed layers.
2. **Editorial luxury** (lifestyle, real estate, agency): high-contrast variable serif display, muted tones, optional fine grain. Watch for: the warm-cream AI default and the saturated editorial-typographic lane (`brand.md`). Needs a real brand reason.
3. **Soft structuralism** (consumer, health, portfolio): silver-grey or white base, bold grotesk display, airy components with very diffused ambient shadows.

### Layout
1. **Asymmetric bento:** grid of varied cell sizes (one 8-col × 2-row cell beside stacked 4-col cells). Mobile: one column, ~1.5rem gaps, all spans reset.
2. **Z-axis cascade:** elements overlap like physical cards, some with a slight -2° / 3° rotation. Mobile (<768px): remove rotations and negative-margin overlaps; overlaps create touch-target conflicts.
3. **Editorial split:** large type on one half, interactive image pills or staggered cards on the other. Mobile: stacked full width, type first; keep horizontal scroll only if needed.

Any asymmetric layout collapses to one column below 768px.

---

## 2. Component techniques

### 2.A Double bezel (nested enclosure)
A container that looks machined: a glass plate sitting in an aluminum tray.
* **Outer shell:** subtle tinted background (~5% ink), hairline ring, small padding (6-8px), large radius (e.g. 2rem).
* **Inner core:** its own background, a faint inner top highlight (`inset 0 1px 1px rgb(255 255 255 / .15)`), and a concentric radius: `calc(outer-radius - shell-padding)`.
* Use for: one hero media frame, a featured card, a pricing highlight. **Not** for every card (SKILL.md: cards are the lazy answer; nested cards are always wrong; a bezel is one deliberate frame, not a card inside a card).

### 2.B Button with nested trailing icon
* Pill button (full radius), generous padding (~0.75rem × 1.5rem).
* A trailing arrow sits inside its own small circle (~2rem, faint tinted fill), flush with the button's inner right padding.
* Hover: the inner circle translates diagonally (~4px right, 1px up) and scales ~1.05; press scales the whole button to 0.98.
* Note: frontend-design lists a `→` appended to every link and button as a template tell. Use the nested icon on the primary CTA only.

### 2.C Floating island nav
* Closed: a detached pill (`margin-top: 1.5rem`, centered, `width: max-content`, full radius). Glass is allowed here: nav is a fixed navigation-layer element.
* Hamburger morph: lines rotate into an X (not disappear).
* Open: full-screen overlay; links enter with a short stagger (translate-y + opacity, 50-100ms apart). Respect reduced motion.
* Keep: one line, 64-80px height (`taste-rules.md`), visible focus, current-page state.

### 2.D Magnetic / tactile hover
* Press: `scale(0.98)` on `:active`.
* Magnetic pull toward the cursor: only for high `MOTION_INTENSITY` brand pages, pointer devices only (`@media (hover: hover) and (pointer: fine)`), driven by motion values / transforms outside the render cycle, disabled under reduced motion.

### 2.E Spatial rhythm
* Generous section spacing for brand pages (6-10rem), within the hero padding cap (`taste-rules.md`). Vary it for rhythm; uniform padding everywhere is its own monotony.

---

## 3. Upgrade techniques

### Typography
* Variable-font animation: interpolate weight or width on scroll or hover.
* Outline-to-fill: text starts as a stroke and fills on entry.
* Text mask reveal: large type as a window onto video or imagery.

### Layout
* Broken grid: elements deliberately overlap, bleed off-screen, or offset.
* Whitespace maximization: aggressive negative space to force focus on one element.
* Parallax card stack: sections stick and physically stack on scroll.
* Split-screen scroll: two halves moving in opposite directions.

### Motion
* Smooth scroll with inertia (Lenis). Only when the page earns a heavier cinematic feel; never fight native scroll on content-heavy pages; disable under reduced motion.
* Staggered entry within one group where sequence matters (not the same entrance on every section).
* Springs for gesture-driven, interruptible motion.
* Scroll-driven reveals: expanding masks, wipes, draw-on SVG paths tied to scroll progress.

### Surface
* Glass done properly: blur plus a 1px inner border plus a faint inner shadow for edge refraction, with a solid fallback under `prefers-reduced-transparency`. Fixed layers only.
* Spotlight borders: card borders lit under the cursor (pointer devices).
* Grain overlay: fixed, `pointer-events: none` pseudo-element, very low opacity.
* Tinted shadows: carry the background hue instead of black.

### Motion curve for these techniques
`cubic-bezier(0.32, 0.72, 0, 1)` (a strong ease-out) at 500-800ms for large entrances; 150-300ms for state changes. **[merged]** The source's "800ms+ blur fade-up on every element as it enters" is replaced by SKILL.md's rule: reveals enhance an already-visible default and fit what they reveal.

---

## 4. Pattern vocabulary

Names to communicate and plan with. Implementations belong to the motion and scroll skills (`web-motion-ui` to `web-motion-scroll`).

**Heroes:** asymmetric split, editorial manifesto (type only), video/media mask (type as mask over video), kinetic type, curtain reveal, scroll-pinned hero.

**Navigation and menus:** dock magnification, magnetic button, gooey menu, dynamic island (morphing status pill), radial menu, floating speed dial, mega-menu reveal.

**Layouts:** bento, masonry, chroma grid (tiles with slowly animating gradients), split-screen scroll, sticky-stack sections.

**Cards and containers:** parallax tilt card, spotlight border card, glass panel, holographic foil card, swipe stack, morphing modal (button expands into its dialog).

**Scroll:** sticky stack, horizontal scroll hijack, sequence scroll (video or 3D frames tied to scroll), zoom parallax, scroll progress path (SVG line drawing), liquid swipe transition.

**Galleries:** dome gallery, coverflow, drag-to-pan canvas, accordion image slider, hover image trail, glitch image.

**Type:** kinetic marquee (max one per page), text mask reveal, text scramble, circular text path, gradient stroke animation, kinetic type grid.

**Micro-interactions:** particle burst on success, skeleton shimmer, direction-aware hover fill, ripple click, SVG line draw, mesh gradient background, lens blur depth (blur background to focus a foreground action).
