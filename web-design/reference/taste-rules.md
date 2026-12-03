# Taste rules: brief reading, layout discipline, AI tells, pre-flight

Merged from `design-taste-frontend` (Leonxlnx/taste-skill, MIT). Loaded for every **brand-register** task (landing pages, marketing sites, portfolios, redesigns). For product UI (dashboards, tools), only Sections 4-7 apply.

Where a rule here conflicts with SKILL.md, SKILL.md wins. Conflicts already resolved are marked **[merged]** with the reason in `MERGE-LOG.md`.

---

## 1. Brief inference (before anything else)

### 1.A Signals to read first
1. **Page kind:** landing (SaaS / consumer / agency / event), portfolio (dev / designer / studio), redesign (preserve vs overhaul), editorial / blog.
2. **Vibe words** the user used: "minimalist", "calm", "Linear-style", "Awwwards", "brutalist", "Apple-y", "playful", "serious B2B", "editorial", "glassy", "dark tech".
3. **Reference signals:** URLs, screenshots, products named, competitors.
4. **Audience:** procurement panel vs. design-conscious consumer vs. recruiter. The audience picks the aesthetic, not your taste.
5. **Existing brand assets:** logo, color, type, photography. For redesigns these are starting material (see `redesign.md`).
6. **Quiet constraints:** accessibility-first audiences, public sector, regulated industries, kids' products. These override aesthetic preference.

### 1.B The one-line Design Read
Before code, state: **"Reading this as: \<page kind> for \<audience>, with a \<vibe> language, leaning toward \<system or aesthetic family>."**

The Design Read sits alongside the shape brief's scene sentence, color strategy, and anchor references (see `shape.md`); it does not replace them.

### 1.C Ambiguity
Ask exactly **one** clarifying question, and only when the read genuinely diverges ("Closer to Linear-clean or Awwwards-experimental?"). If you can infer confidently, declare the read and proceed. **[merged]** When running `shape` or `craft`, follow their interview cadence instead (2-3 questions per round).

---

## 2. The three dials

Set after the Design Read. They gate layout, motion and density decisions.

* **`DESIGN_VARIANCE`**: 1 = perfect symmetry, 10 = artsy chaos
* **`MOTION_INTENSITY`**: 1 = static, 10 = cinematic / physics
* **`VISUAL_DENSITY`**: 1 = art gallery / airy, 10 = cockpit / packed data

Baseline `8 / 6 / 4`, overridden by the read. State the chosen values in the brief.

### 2.A Read → dials
| Signal | VARIANCE | MOTION | DENSITY |
|---|---|---|---|
| minimalist / clean / calm / editorial / Linear-style | 5-6 | 3-4 | 2-3 |
| premium consumer / Apple-y / luxury / brand | 7-8 | 5-7 | 3-4 |
| playful / Awwwards / experimental / agency | 9-10 | 8-10 | 3-4 |
| landing page / portfolio / marketing (default) | 7-9 | 6-8 | 3-5 |
| trust-first / public sector / regulated / a11y-critical | 3-4 | 2-3 | 4-5 |
| redesign, preserve | match existing | +1 | match existing |
| redesign, overhaul | +2 | +2 | match existing |

### 2.B Presets
| Use case | VARIANCE | MOTION | DENSITY |
|---|---|---|---|
| Landing (SaaS, mainstream) | 7 | 6 | 4 |
| Landing (agency / creative) | 9 | 8 | 3 |
| Landing (premium consumer) | 7 | 6 | 3 |
| Portfolio (designer / studio) | 8 | 7 | 3 |
| Portfolio (developer) | 6 | 5 | 4 |
| Editorial / blog | 6 | 4 | 3 |
| Public-sector service | 3 | 2 | 5 |

### 2.C Dial definitions
**DESIGN_VARIANCE**
* 1-3: symmetrical grid, equal paddings, centered alignment.
* 4-7: offset overlaps (`margin-top: -2rem`), varied aspect ratios (4:3 next to 16:9), left-aligned headers over centered data.
* 8-10: masonry, fractional grids (`2fr 1fr 1fr`), large empty zones (`padding-left: 20vw`).
* Mobile override (4-10): asymmetric layouts collapse to a single column below 768px (`width: 100%`, ~16px side padding, ~32px vertical).

**MOTION_INTENSITY**
* 1-3: no automatic animation. `:hover` / `:active` only.
* 4-7: fluid CSS, `cubic-bezier(0.16, 1, 0.3, 1)` (ease-out-expo family), `animation-delay` cascades, transform + opacity.
* 8-10: scroll-triggered choreography, parallax, scroll-driven animation (CSS `animation-timeline` or GSAP ScrollTrigger).
* **[merged]** Curves: ease-out exponential family only (quart / quint / expo). No bounce, no elastic, no `linear` / `ease-in-out` for UI transitions. Springs are allowed for gesture-driven or interruptible motion.

**VISUAL_DENSITY**
* 1-3: huge section gaps (8-12rem).
* 4-7: standard spacing (4-6rem).
* 8-10: tight paddings, no card boxes, 1px lines separate data, tabular figures for all numbers.

---

## 3. Anti-default discipline

Do not default to: AI purple/blue gradients, centered hero over dark mesh, three equal feature cards, glassmorphism everywhere, infinite micro-loops everywhere, Inter + slate-900. Reach past them deliberately based on the read.

### 3.A Typography
* Fonts: follow the **font selection procedure and reflex-reject list in `brand.md`** **[merged]**. This replaces the font suggestion lists in the source skills (several suggested fonts, such as Outfit and Plus Jakarta Sans, are on the reject list).
* **Serif discipline:** "it feels creative / premium" is not a reason for serif. Serif needs a stated reason tied to this brand (editorial, luxury, publication, heritage) **[merged]**. Equally, sans is not automatically safe; both go through the brand.md procedure.
* **Emphasis inside a headline:** prefer no single-word accent at all (frontend-design tell). If emphasis is truly needed, use italic or bold of the **same** family, never an injected second family.
* **Italic descender clearance:** italic display words with `y g j p q` need `line-height ≥ 1.1` plus a little bottom padding, or descenders clip.

### 3.B Color
* Max one accent under the **Restrained** strategy; Committed / Full palette / Drenched follow `colorize.md` **[merged]**.
* Accent saturation: avoid neon; keep accents in harmony with the neutrals.
* **The Lila rule:** AI purple/blue glow is banned as a default. If the brand is purple, embrace it with intent.
* **Color consistency lock:** once an accent is chosen it is used on the whole page. No blue CTA appearing in section 7 of a warm-grey site.
* **One gray family per project.** Never mix warm and cool grays.
* **Premium-consumer palette ban:** for cookware / wellness / artisan / luxury / DTC briefs, the default reach of warm cream backgrounds (`#f5f1ea`, `#f7f5f1`, `#fbf8f1`, `#efeae0`, `#ece6db`, `#faf7f1`, `#e8dfcb`) + brass/clay/oxblood/ochre accents (`#b08947`, `#b6553a`, `#9a2436`, `#9c6e2a`, `#bc7c3a`, `#7d5621`) + espresso text (`#1a1714`, `#1a1814`, `#1b1814`) is banned unless the brief names it. Rotate families instead: cold luxury (silver, chrome, smoke), forest (deep green, bone, amber), black and tan, cobalt + one neutral, terracotta + slate, olive + brick, monochrome + one saturated pop.
* **Black:** see SKILL.md Color rules **[merged]**. Pure `#000` and the tinted near-blacks (`#0B0B0B`, `#111`) are both defaults; choose the darkest value on purpose for this brand.

### 3.C Layout diversification
* **Anti-center bias:** when `DESIGN_VARIANCE > 4`, avoid centered hero / H1. Use split screen, left content + right asset, asymmetric whitespace, or scroll-pinned structures. Centered is fine for manifesto / launch briefs where the message is the design, and for image-led full-bleed heroes (`brand.md`).

### 3.D Materiality, shadows, cards
* Cards only when elevation communicates real hierarchy. Otherwise group with a top border, dividers, or negative space.
* Shadows are tinted toward the background hue. No pure-black drop shadows on light backgrounds. Keep one consistent light direction.
* `VISUAL_DENSITY > 7`: generic card containers are banned.
* **Shape consistency lock:** one corner-radius system per page (all sharp, all soft 12-16px, or pill for interactive), or a documented mixed rule ("buttons pill, cards 16px, inputs 8px") followed everywhere. Inner radii are smaller than outer radii for concentric curves.

---

## 4. Interactive states (all registers)

Always build the full cycle, not just the static success state:
* **Loading:** skeletons shaped like the final layout; avoid generic spinners.
* **Empty:** composed, and says how to populate.
* **Error:** inline for forms, contextual toast only for transient errors. No `window.alert()`.
* **Tactile feedback:** `:active` → `scale(0.98)` or `translateY(1px)`.
* **Focus:** visible focus ring on every interactive element.
* **Current page:** active nav item is visibly different.
* **Button contrast check:** every CTA label ≥ 4.5:1 against its own background (3:1 for ≥18px text). Ghost buttons over photos need a scrim, backdrop, or stroke.
* **CTA wrap ban:** CTA labels fit on one line at desktop. Shorten (primary CTAs ≤ 3 words) or widen; never constrain CTA `max-width`.
* **No duplicate CTA intent:** one label per intent per page ("Get in touch" and "Let's talk" both on one page is a fail).
* **Form contrast check:** inputs, placeholders, labels, helper text, focus rings, errors all pass AA against the section background.
* **Forms:** label above input, helper text below label or input, error below input. Never placeholder-as-label.
* **Dead links:** no `href="#"`. Link somewhere real or visually disable.

---

## 5. Layout discipline (brand register, hard rules)

These are hard rules for the brand register, not guidance. Only an explicit instruction in the user's brief overrides one, and the override applies to that rule only.

* **Hero fits the first viewport:** headline ≤ 2 lines at desktop, subtext ≤ 20 words and ≤ 4 lines, CTAs visible without scrolling. If it doesn't fit, cut copy or reduce scale.
* **Hero font scale:** plan type and image size together. Headline > 6 words: start around 2.25-3.75rem, not 5-6rem. 3-5 word headlines may go larger, within SKILL.md's 6rem ceiling.
* **Hero top padding cap:** ≤ ~6rem at desktop. Need more air? Grow the type or asset instead.
* **Hero stack ≤ 4 text elements:** (1) zero or one eyebrow / brand strip, (2) headline, (3) subtext, (4) one primary + max one secondary CTA. No tagline under CTAs, trust micro-strip, pricing teaser, feature bullets or avatar row inside the hero.
* **Logo wall lives under the hero,** never inside it. Logos only, no category label under each logo. Use real SVG logos (Simple Icons, devicon) and check both themes.
* **Navigation:** one line at desktop (≥1024px), height 64-80px. Condense or move to a menu rather than wrap.
* **Eyebrow restraint (mechanical):** max **1 eyebrow per 3 sections**, hero counts as one. If section A has one, the next two cannot. Count `uppercase` + wide-tracking labels above headlines; count must be ≤ ceil(sections / 3). Better still, drop them.
* **Section layout repetition ban:** each layout family (3-column image cards, full-width quote, split text-image...) appears at most once per page. An 8-section page uses at least 4 families.
* **Zigzag cap:** max 2 consecutive image+text split sections.
* **Split-header ban:** "big headline left + small explainer paragraph right" as a section header is banned by default. Stack them (headline, then body at ≤65ch) unless the right column carries a real visual.
* **No floating top-right sub-text** in section headings.
* **Bento rhythm:** vary composition; exactly as many cells as content items (no empty cells); at least 2-3 cells with real visual variation (image, pattern, tint), not all text on white.
* **Mobile collapse is declared per section:** every multi-column layout states its <768px fallback in the same component.
* **Viewport units:** full-height sections use `min-height: 100dvh`, never `height: 100vh` (iOS Safari jump).
* **Container:** content max-width ~1200-1440px with auto margins.
* **Grid over flex-math:** no `calc(33% - 1rem)` flex widths; use Grid.
* **Align across columns:** in card groups and pricing tables, pin buttons to the bottom and start feature lists at the same y-position. Apply optical (1-2px) adjustments where math-centering looks wrong.

---

## 6. Content

### 6.A Density
* Default section shape: headline ≤ 8 words, sub-paragraph ≤ 25 words, one visual or one CTA.
* No data-dump sections (20-row tables, 30-item award lists). Show top 3-5 plus "View all", or move it to its own page.
* Lists > 5 items get a better component: grouped 2-column split, card grid, tabs, scroll-snap pills, carousel, or one marquee.
* Spec sheets: no `border-bottom` on every row. Group into 2-3 clusters, or feature 3-4 hero specs and disclose the rest.

### 6.B Copy self-audit (before ship)
Re-read every visible string (headlines, labels, buttons, alt text, footer, errors). Rewrite anything grammatically broken, with an unclear referent, cute-but-wrong wordplay, or "LLM trying to sound thoughtful". Boring and clear beats clever and wrong.
* **Fake-precise numbers:** values like `92%`, `4.1×`, `48k` must come from real data or be labeled as sample data. Never invent precision the brand doesn't claim.
* **One copy register per page:** don't mix terminal-mono metadata, editorial prose and marketing punch unless the brand voice calls for it.
* Plain specific language. No "Elevate", "Seamless", "Unleash", "Next-Gen", "Revolutionize", "Delve", "Tapestry", "In the world of" (plus SKILL.md's buzzword list).
* Sentence case headings, not Title Case On Every Word.
* No exclamation marks in success messages; no "Oops!" errors.
* No Lorem Ipsum. No "John Doe" / "Acme" / "Nexus" placeholder names. Realistic, locale-appropriate names when samples are needed.

### 6.C Quotes and testimonials
* Quote body ≤ 3 lines. Cut longer quotes.
* Attribution: name + role (+ company). Never a first name alone.
* Typographic quotes (" ") or none, never straight ASCII quotes as display.

### 6.D Images
**[merged]** Image sourcing follows `brand.md` Imagery (verified Unsplash URLs or real project assets; image-led briefs must ship imagery). Additions from this source:
* If an image-generation tool is available, use it for section-specific assets (see `codex.md` for the gated flow).
* `https://picsum.photos/seed/{descriptive-seed}/{w}/{h}` is acceptable **only in prototypes and sketches**, never in shipped pages.
* If no image source is possible, leave clearly labeled slots and tell the user which images are needed and where. Never fill the gap with div-based fake screenshots.
* **Div-based fake product UI is banned** (fake dashboards, task lists, terminals built from styled divs). Use a real screenshot, a generated image, a real mini component, or no preview.
* Hand-rolled decorative SVG illustrations are discouraged unless requested or trivially geometric. Icon glyphs come from an icon library.

### 6.E Theme lock
One theme per page. Sections don't invert (no cream section sandwiched between dark ones). Tints within the same family are fine. A single deliberate "theme switch on scroll" device is allowed once, if the brief calls for it.

---

## 7. Motion rules from this source

Additive to SKILL.md Motion and `animate.md`.
* **Motion must be motivated:** each animation answers "what does this communicate?" (hierarchy, storytelling, feedback, state change). "It looked cool" is not an answer.
* **Motion claimed, motion shown:** if `MOTION_INTENSITY > 4`, the page actually moves (hero entrance, key-section reveals, CTA hover). If working motion can't be shipped in scope, drop the dial to 3 and ship clean static. Never half-built motion.
* **Max one marquee per page.**
* **No perpetual micro-loops on informational content.** Loops (pulse, shimmer, typewriter) only where they carry meaning (live status, loading).
* **Banned implementations:** `window.addEventListener('scroll', ...)`, scroll progress read from `window.scrollY` into framework state, `requestAnimationFrame` loops writing framework state. Use IntersectionObserver, CSS scroll-driven animations (`animation-timeline: view()`), GSAP ScrollTrigger, or the framework's motion-value primitives.
* **Pinned scroll patterns** (sticky stack, horizontal pan): pin with `start: "top top"`, pin the wrapper and scrub the inner track, set scroll length to the travel distance, clean up on unmount, and disable under reduced motion. Full implementations: the `web-motion-scroll` skill (`reference/scrolltrigger.md`).
* **Don't mix animation engines** (GSAP and Motion) on the same element tree.
* Reduced motion: loops, parallax, scroll-hijack and magnetic effects collapse to static or instant.

### 7.A Performance guardrails
* Animate `transform` and `opacity` (plus the premium materials SKILL.md allows: blur, clip-path, mask, filter) only when they stay smooth; never `top/left/width/height`.
* `will-change` only on elements actively animating.
* `backdrop-filter` only on fixed or sticky elements (nav, overlays), never on large scrolling areas.
* Grain / noise overlays only on a fixed, `pointer-events: none` pseudo-element, never on scrolling containers.
* Core Web Vitals targets: LCP < 2.5s (preload the hero image), INP < 200ms, CLS < 0.1 (reserve space for images, fonts, embeds). Lazy-load heavy libraries (Three.js, large motion libs) below the fold.

---

## 8. AI tells (forbidden unless the brief asks)

Additive to SKILL.md Absolute bans. Duplicates removed.

**Visual**
* No neon / outer glows by default. Use inner borders or tinted shadows.
* No custom mouse cursors.
* No oversized H1 that only screams; control hierarchy with weight and color.
* No "3 equal feature cards" row.
* No purple/blue AI gradient, no perfectly even 45° linear gradient washes.

**Hero and labels**
* No version labels in the hero (`V0.6`, `BETA`, `EARLY ACCESS`) unless it really is a launch.
* No "Brand · No. 01" micro-meta lines.
* No section-number eyebrows (`001 · Capabilities`), no `01 / 4` pagination on tiles, no "Index of Work, 2018-2026" range labels.
* No generic step labels ("Step 1 / Stage 1 / Phase 01"). The step's verb is the label ("Install", "Configure", "Ship").
* No scroll cues ("Scroll", "↓ scroll to explore", mouse-wheel icons).
* No decoration text strip at hero bottom ("BRAND. MOTION. SPATIAL.").
* No vertical rotated text unless agency / experimental and compositionally justified.
* No crosshair or hairline grid lines as decoration.

**Separators and dots**
* Middle dot `·` max one per line in metadata; don't make it the universal separator.
* No decorative colored status dots. Only real semantic state, max one per section.

**Images and captions**
* No pills or tags overlaid on photos.
* No fake photo-credit captions ("Plate 03 · House archive"). Credit only real photographers.

**Copy**
* No poetic section labels ("Field notes", "On our desks", "Quietly trusted by"). Use plain labels or none.
* No micro-meta sentences under headings ("Each of these is a feature we ship today...").
* No mock-humble industry references in body copy.
* No locale / time / weather strips unless the brand is genuinely place- or timezone-based. A footer address is fine.
* No version footers (`v1.4.2`, `Build 0048`) on marketing pages; no fake live counters.

**Lists and data viz**
* No `border-top` + `border-bottom` on every row of a long list.
* No progress/score bars with filled background tracks as comparison visuals on landing pages.

**Dashes** **[merged]**
* No em dashes (`—`) or en dashes (`–`) used as separators in user-facing copy: headlines, labels, buttons, quotes, attribution, captions, alt text. Use commas, colons, periods, parentheses. Number and date ranges use a hyphen (`2018-2026`). Also no `--` substitute.

**Components** (from redesign audit, apply when generic)
* Default filled + ghost button pair everywhere: add text links / tertiary styles.
* Accordion FAQ by reflex: consider side-by-side list or inline disclosure first.
* 3-card testimonial carousel with dots: consider a single strong quote or a wall.
* 3-tower pricing table: emphasize the recommended tier with color and content, not just height.
* Modals for simple actions: prefer inline editing or expandable sections.
* Sun/moon toggle by reflex: consider system preference or a settings control.
* 4-column footer link farm: keep main paths + legal links.
* Cliché icon metaphors (rocket = launch, shield = security): pick a less obvious glyph.
* Inconsistent icon stroke widths: standardize one stroke weight.

---

## 9. Pre-flight check (run before declaring done)

Brand-register pages. If a box can't be honestly ticked, the page is not done.

**Brief**
- [ ] Design Read declared; dials stated and reasoned.
- [ ] Redesign mode detected and audit done (`redesign.md`), if a redesign.
- [ ] Font chosen via the brand.md procedure; nothing from the reflex-reject list without a brand reason.

**Locks**
- [ ] One theme for the page (no inverted sections).
- [ ] One accent, used identically everywhere (Restrained), or the chosen color strategy applied consistently.
- [ ] One corner-radius system.
- [ ] One icon family, one stroke weight.

**Hero and nav**
- [ ] Hero fits the viewport; headline ≤ 2 lines; subtext ≤ 20 words; CTA visible.
- [ ] Hero top padding ≤ ~6rem; ≤ 4 text elements; no trust strip or tagline in the hero.
- [ ] Nav on one line at desktop, height ≤ 80px.

**Structure**
- [ ] Eyebrow count ≤ ceil(sections / 3).
- [ ] No layout family repeated; ≥ 4 families on an 8-section page; ≤ 2 consecutive zigzags.
- [ ] No split-header; no floating corner sub-text.
- [ ] Bento: exact cell count, varied cells.
- [ ] Long lists use a fitting component.
- [ ] Every multi-column section declares its mobile collapse.

**Content**
- [ ] Copy self-audit done; no buzzwords; no fake-precise numbers; sentence case.
- [ ] Zero em/en dashes in user-facing copy.
- [ ] No duplicate CTA intent; no CTA wraps at desktop.
- [ ] Quotes ≤ 3 lines with full attribution.
- [ ] Real, verified imagery where the brief implies it; no div-based fake screenshots; no picsum in shipped pages.
- [ ] None of the Section 8 tells.

**Quality**
- [ ] Button, form and body text contrast pass AA.
- [ ] Every state: hover, focus-visible, active, disabled, loading, empty, error.
- [ ] Motion motivated; claimed motion is shown; ≤ 1 marquee; reduced-motion fallback for everything.
- [ ] No scroll listeners; animation cleanup on unmount.
- [ ] `min-height: 100dvh`, never `100vh`.
- [ ] Core Web Vitals plausible (LCP, INP, CLS).
- [ ] Both themes tested if the page supports both.
