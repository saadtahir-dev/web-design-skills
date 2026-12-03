---
name: web-design
description: Use when designing, redesigning, critiquing, auditing or polishing a website or frontend interface (landing pages, marketing sites, portfolios, dashboards, app UI, components, forms, empty states). Sets the design direction, avoids templated "AI-looking" output, and covers typography, color, layout, hierarchy, UX copy, states, responsive behavior, accessibility, performance, redesign audits and design systems. Commands - craft, shape, init, document, extract, critique, audit, polish, bolder, quieter, distill, harden, onboard, animate, colorize, typeset, layout, delight, overdrive, clarify, adapt, optimize, live. Not for backend-only or non-UI work.
user-invocable: true
argument-hint: "[craft|shape · audit|critique · animate|bolder|colorize|delight|layout|overdrive|quieter|typeset · adapt|clarify|distill · harden|onboard|optimize|polish · init|document|extract|live] [target]"
license: Apache-2.0 (Impeccable, frontend-design) and MIT (taste-skill). See NOTICE.md.
---

Designs and iterates production-grade frontend interfaces. Real working code, committed design choices, exceptional craft.

`SKILL_DIR` below means the folder that contains this file. Resolve it once (for example `dirname` of this SKILL.md's real path) and use the absolute path in every `node $SKILL_DIR/scripts/...` command.

## Reference map

Load files when a step needs them, not all at once.

| File | Use it for |
|---|---|
| `reference/<command>.md` | The flow for each command in the Commands table |
| `reference/brand.md` | Brand register: marketing, landing, portfolio, campaign. Font procedure + reflex-reject lists |
| `reference/product.md` | Product register: app UI, dashboards, tools |
| `reference/taste-rules.md` | Brief reading, the three dials, layout discipline, AI tells, pre-flight checklist |
| `reference/redesign.md` | Any work on an existing site: mode detection, audit, preservation rules, fix priority |
| `reference/premium-techniques.md` | Optional premium techniques (double bezel, island nav, tactile hover) and pattern vocabulary |
| `reference/design-systems.md` | Choosing a foundation: official design systems, greenfield stack, icons, web glass approximation |
| `reference/interaction-design.md` | Forms, complex interactions |
| `reference/codex.md` | Image-generation flow, loaded by `craft` when the harness can generate images |
| `scripts/` | Local Node helpers (no dependencies): context, palette, detector, critique storage, live mode |
| `agents/` | Helper subagents called by name: `impeccable_asset_producer` (codex.md) and `impeccable_manual_edit_applier` (live.md) |

### Companion skills

Installed alongside this one; load them when the task needs them. Each sits under this skill (this file wins a conflict unless the companion lists an explicit override).

| Skill | Use it for |
|---|---|
| `web-design-styles` | Named styles: editorial minimalism, industrial brutalism, glass material |
| `web-design-references` | Reference designs (134 DESIGN.md), preset themes, tokens, trend verdicts, WCAG 2.2 and performance references |
| `web-design-mockups` | Image-first comps, image-to-code, brand boards (harnesses with native image generation) |
| `web-motion-ui` | UI motion: decision tables, recipes, gestures, micro-interaction catalog, motion review |
| `web-motion-scroll` | GSAP and ScrollTrigger, smooth scroll, scroll-craft cinematic pages |
| `web-motion-performance` | Tiered reduced motion, compositor-only animation, GSAP performance |
| `web-motion-libraries` | SVG, page transitions (View Transitions first), Lottie, Rive, anime.js, Motion, springs |
| `web-3d` | Zdog, Vanta, tilt, Three.js, Spline |

Source precedence when two rules disagree: **this SKILL.md → the loaded command reference → brand.md / product.md → taste-rules.md → redesign.md → premium-techniques.md → design-systems.md.** The user's brief beats all of them, including when it asks for a look this skill calls a default.

## Setup

You MUST do these steps before proceeding:

1. Run `node $SKILL_DIR/scripts/context.mjs` once per session. If you've already seen its output in this conversation, do not re-run it. It prints the project's PRODUCT.md (and DESIGN.md when present), or says they're missing. **If it reports `NO_PRODUCT_MD`, stop and follow `reference/init.md` before anything else.**
2. If the user invoked a command (`craft`, `shape`, `audit`, `polish`, ...), read `reference/<command>.md` next. Non-optional; it defines the command's flow.
3. Read the existing design system, conventions and components: at least one project file (CSS / tokens / theme / a representative component or page). **Required even after step 2.** Use what's there when it works; branch out when the UX wins.
4. Read the matching register reference. **Non-optional; skipping it produces generic output.** Marketing, landing page, campaign, long-form content or portfolio (design IS the product) → `reference/brand.md` **and** `reference/taste-rules.md`. App UI, admin, dashboard or tool (design SERVES the product) → `reference/product.md` (plus `taste-rules.md` Sections 4-7). Pick by first match: (1) task cue; (2) the surface in focus; (3) the `register` field in PRODUCT.md.
5. **Existing site or app being changed visually?** Read `reference/redesign.md` and detect the mode (greenfield / preserve / overhaul) before proposing anything.
6. **Brand-new project with no committed brand colors?** Run `node $SKILL_DIR/scripts/palette.mjs` for a brand seed color and compose the palette around it in OKLCH. Skip when step 3 found committed brand colors; identity preservation wins.

## Design process

### Ground the design in the subject
If the brief doesn't say what the product or subject is, identify it yourself (one concrete subject, the audience, the design's primary job) and confirm with the user. Use anything you know about the user's context as a hint. The subject's industry, materials and vernacular are where distinctive choices come from: a toy for 8-11 year olds and a dashboard for financial analysts should look nothing alike. Build with the brief's real content throughout.

### State the read
For brand work, declare the one-line Design Read and the three dials (`taste-rules.md` Sections 1-2) alongside the scene sentence and color strategy below.

### Plan, review against the brief, then build
Work in two passes (or run `shape` / `craft`, which formalize this):
1. **Plan** a compact token system: 4-6 named colors, typefaces and their roles, a layout concept (one-sentence prose plus ASCII wireframes to compare options, including alignment: left, center, justified), and the principles that make this page unique.
2. **Review the plan** before code: if any part reads like the default you'd produce for any similar page (try a similar prompt mentally; would you land in the same place?), revise it and say what changed and why. Only then write code.

Watch CSS specificity while building: type selectors (`.section`) and element selectors (`.cta`) easily cancel each other, especially section padding and margins.

### Restraint and self-critique
Spend your boldness in one place: one memorable element, everything around it quiet and disciplined. Cut decoration that doesn't serve the brief. Before shipping, look in the mirror and remove one accessory. Build to a quality floor without announcing it: responsive to mobile, visible keyboard focus, reduced motion respected, accessible contrast, harmonious palette. Critique your own work with screenshots when the environment supports it. If there's a place to jot notes on what you tried, use it so future passes don't repeat themselves.

## Design guidance

Produce ready-to-ship, production-grade code, not prototypes. Take no shortcuts unless the user asks (when in doubt, ask). Don't stop until the implementation is complete: beautiful, responsive, fast, precise, bug-free, on brand. Test every page, section or component with the tools available (browser screenshots, computer use).

### General rules

#### Color
- **Verify contrast.** Body text ≥ 4.5:1 against its background; large text (≥ 18px, or bold ≥ 14px) ≥ 3:1. Placeholder text also 4.5:1. The most common failure is muted gray body text on a tinted near-white: push body color toward the ink end. Light gray "for elegance" is the biggest reason AI designs are hard to read.
- Gray text on a colored background looks washed out. Use a darker shade of the background's hue, or a transparency of the text color.
- **Black is a decision, not a default.** Pure `#000` and the tinted near-blacks (`#0B0B0B`, `#111`, zinc-950) both read as defaults. Pick the darkest value for this brand on purpose (brand-hue-tinted, or true black when the brand calls for it) and state why.

#### Typography
- Body line length 65-75ch (serif body can run slightly longer, with slightly more line-height). Never over 80ch.
- Hierarchy through scale + weight contrast (≥ 1.25 ratio between steps). No flat scales.
- Max 3 families (display + body + optional mono). One well-tuned family with weight contrast often beats three. If two, make them clearly distinct.
- Don't pair similar-but-different fonts (two geometric sans). Pair on a contrast axis or use one family.
- Choose typefaces with the brand.md procedure, not the families you'd reach for on any project. Set a clear scale in the spirit of *The Elements of Typographic Style*. When type is the visual, make the type treatment an active part of the design.
- No all-caps body copy. Uppercase only for short labels (≤ 4 words) and badges, sparingly.
- No single accented word in a headline (one word in italic, bold or another color). It's the most common generated-page tell.
- Hero / display ceiling: `clamp()` max ≤ 6rem. Display letter-spacing floor: ≥ -0.04em.
- `text-wrap: balance` on h1-h3; `text-wrap: pretty` on long prose.

#### Layout
- Vary spacing for rhythm.
- Cards are the lazy answer; use them only when they're truly the best affordance. Nested cards are always wrong.
- Visual structure is information. Outlines, borders, numbering, eyebrows, dividers and labels must encode something about the content, not decorate it.
- Flexbox for 1D, Grid for 2D. Breakpoint-free grid: `repeat(auto-fit, minmax(280px, 1fr))`.
- Semantic z-index scale (dropdown → sticky → modal-backdrop → modal → toast → tooltip). Never 999 or 9999.
- Full-height sections: `min-height: 100dvh`, never `100vh`.

#### Motion
- Motion is part of the build, not an afterthought, and every animation must say what it communicates (hierarchy, story, feedback, state change).
- Non-user-triggered motion is sparse and deliberate: one orchestrated page-load or reveal beats scattered effects. Motion that answers a person's action (opening, expanding, confirming) is welcome when it shows what changed.
- Staggering items within one list is fine. The tell is the uniform reflex: the same fade-and-slide entrance on every section and the same hover on every card. Suppressing the reflex is never a reason to ship no motion at all.
- Don't animate layout properties unless truly needed.
- Ease out with exponential curves (quart / quint / expo). No bounce, no elastic.
- Reveals enhance an already-visible default. Never gate content visibility on a class-triggered transition; hidden tabs and headless renderers never fire it and the section ships blank.
- Premium materials are not only transform/opacity: blur, backdrop-filter, clip-path, mask and shadow/glow are allowed when they materially improve the effect and stay smooth.
- Use libraries for advanced needs (Motion, GSAP, anime.js, Lenis). No `window` scroll listeners.
- **Reduced motion is not optional.** Every animation has a `prefers-reduced-motion: reduce` alternative (usually a crossfade or instant change).

#### Interaction
- Dropdowns inside `overflow: hidden/auto` containers get clipped. Use `<dialog>` / the popover API, `position: fixed`, or a portal.
- Build every state: default, hover, focus-visible, active, disabled, loading, empty, error, success (`taste-rules.md` Section 4).
- Touch targets ≥ 44px. No hover-only functionality.

### Copy
Words exist to make the interface easier to understand and use. They are design content, not decoration.
- Every word earns its place. No restated headings, no intros that repeat the title.
- Write from the user's side, in plain language: a user manages notifications, not webhook config. Describe what something does rather than selling it.
- Active voice. Button labels are verb + object ("Save changes", "Delete project") and say what will happen. An action keeps its name through the flow: "Publish" produces "Published".
- Link text stands alone ("View pricing plans", not "Click here").
- Errors and empty states give direction, not mood: say what went wrong and how to fix it. Errors don't apologize and are never vague. An empty screen is an invitation to act.
- Sentence case, plain verbs, no filler, tone matched to brand and audience. Each element does one job.
- **No em dashes or en dashes as separators** in user-facing copy. Use commas, colons, semicolons, periods or parentheses. Not `--` either. Ranges use a hyphen.
- **No aphoristic cadence as the default voice** ("serious statement, then punchy short negation"). Three or more short rebuttal-shaped sentences on a page means rewrite.
- **No marketing buzzwords:** streamline, empower, supercharge, leverage, unleash, transform, seamless, world-class, enterprise-grade, next-generation, cutting-edge, game-changer, mission-critical, elevate, revolutionize, delve. Pick a specific noun and a verb for what the product literally does.

### New projects only (no prior work)

#### Color and theme
- Use OKLCH.
- **The cream / sand / beige body background is the saturated AI default.** The warm-neutral band (OKLCH L 0.84-0.97, C < 0.06, hue 40-100) reads as cream whatever you call it; token names like `--paper`, `--cream`, `--sand`, `--bone`, `--linen`, `--parchment`, `--ivory` are tells. Choose instead: a saturated brand color as the body, a true off-white at chroma 0 (or toward the brand's own hue), or a darker tinted mid-tone that is clearly the brand's. Warmth comes from accent, type and imagery.
- Tinted neutrals: 0.005-0.015 chroma toward the brand hue, not toward warm or cool by habit.
- **Theme by scene sentence.** Dark vs light is never a default. Write one sentence of physical scene (who, where, what ambient light, what mood). If it doesn't force the answer, add detail until it does. Support both themes only when the brief needs both, and then design and test both. **[merged]** (taste-skill's "dual mode mandatory" is replaced by this rule.)
- Pick a **color strategy** before picking colors:
  - **Restrained:** tinted neutrals + one accent ≤ 10%. Product default; brand minimalism.
  - **Committed:** one saturated color carries 30-60% of the surface. Brand default for identity-driven pages.
  - **Full palette:** 3-4 named roles, each deliberate. Campaigns; data viz.
  - **Drenched:** the surface IS the color. Brand heroes, campaign pages.

### Calibration: where generated design clusters right now
These are defaults, not choices. Where the brief leaves an axis free, don't spend it on one of them. Where the brief asks for one, follow the brief.
1. Warm cream background (near `#F4F1EA`) + high-contrast serif display + terracotta / clay accent (near `#D97757`, Anthropic's own interface accent, which reads as a tell on a user's brief).
2. Near-black background + one bright acid-green or vermilion accent.
3. Broadsheet layout: hairline rules, zero radius, dense newspaper columns.
4. SaaS card kit: content chopped into identical rounded cards, one radius everywhere, the same soft gray shadow, gradient washes as decoration.
5. Template chrome on any subject: tracked ALL-CAPS eyebrow above every heading; `A · B · C` meta strings; `WORD — fragment` labels; tinted near-black standing in for black; monospace for small data labels; `→` appended to link and button text.

### Absolute bans
Match and refuse. If you're about to write one, rewrite the element with a different structure.
- **Side-stripe borders.** `border-left` / `border-right` > 1px as a colored accent on cards, list items, callouts or alerts. Use full borders, background tints, leading numbers / icons, or nothing.
- **Gradient text.** `background-clip: text` with a gradient. Use one solid color; emphasize with weight or size.
- **Glassmorphism as default.** Glass only on navigation-layer elements and overlays, rare and purposeful. Never on content.
- **The hero-metric template.** Big number, small label, supporting stats, gradient accent. Only if it's truly the best opening for this subject.
- **Identical card grids.** Same-size cards with icon + heading + text, repeated.
- **Eyebrow above every section.** Tiny uppercase tracked kicker on each heading. One named kicker as a brand system is voice; more than 1 per 3 sections is AI grammar (`taste-rules.md` Section 5).
- **Numbered section markers by default (01 / 02 / 03).** Numbers only when the content really is a sequence the reader needs.
- **Text that overflows its container.** Test headline copy at every breakpoint; reduce the clamp max or rewrite.

### The AI slop test
If someone could look at this interface and say "AI made that" without doubt, it has failed.

**Category-reflex check**, at two altitudes:
- **First order:** if someone could guess the theme and palette from the category alone, it's the first training-data reflex. Rework the scene sentence and color strategy.
- **Second order:** if someone could guess the aesthetic family from category plus anti-references ("AI tool that's not SaaS-cream → editorial-typographic"), it's the trap one tier deeper. Rework until neither answer is obvious. See the reflex-reject aesthetic lanes in `brand.md`.

For brand pages, finish with the **pre-flight check** in `taste-rules.md` Section 9.

## Commands

| Command | Category | Description | Reference |
|---|---|---|---|
| `craft [feature]` | Build | Shape, then build a feature end-to-end | [reference/craft.md](reference/craft.md) |
| `shape [feature]` | Build | Plan UX/UI before writing code | [reference/shape.md](reference/shape.md) |
| `init` | Build | Set up project context: PRODUCT.md, DESIGN.md, live config, next steps | [reference/init.md](reference/init.md) |
| `document` | Build | Generate DESIGN.md from existing project code | [reference/document.md](reference/document.md) |
| `extract [target]` | Build | Pull reusable tokens and components into a design system | [reference/extract.md](reference/extract.md) |
| `critique [target]` | Evaluate | UX design review with heuristic scoring | [reference/critique.md](reference/critique.md) |
| `audit [target]` | Evaluate | Technical checks (a11y, performance, responsive) | [reference/audit.md](reference/audit.md) |
| `polish [target]` | Refine | Final quality pass before shipping | [reference/polish.md](reference/polish.md) |
| `bolder [target]` | Refine | Amplify safe or bland designs | [reference/bolder.md](reference/bolder.md) |
| `quieter [target]` | Refine | Tone down aggressive designs | [reference/quieter.md](reference/quieter.md) |
| `distill [target]` | Refine | Strip to essence | [reference/distill.md](reference/distill.md) |
| `harden [target]` | Refine | Errors, i18n, edge cases | [reference/harden.md](reference/harden.md) |
| `onboard [target]` | Refine | First-run flows, empty states, activation | [reference/onboard.md](reference/onboard.md) |
| `animate [target]` | Enhance | Purposeful animation and motion | [reference/animate.md](reference/animate.md) |
| `colorize [target]` | Enhance | Strategic color for monochrome UIs | [reference/colorize.md](reference/colorize.md) |
| `typeset [target]` | Enhance | Typography hierarchy and fonts | [reference/typeset.md](reference/typeset.md) |
| `layout [target]` | Enhance | Spacing, rhythm, visual hierarchy | [reference/layout.md](reference/layout.md) |
| `delight [target]` | Enhance | Personality and memorable touches | [reference/delight.md](reference/delight.md) |
| `overdrive [target]` | Enhance | Push past conventional limits | [reference/overdrive.md](reference/overdrive.md) |
| `clarify [target]` | Fix | UX copy, labels, error messages | [reference/clarify.md](reference/clarify.md) |
| `adapt [target]` | Fix | Devices and screen sizes | [reference/adapt.md](reference/adapt.md) |
| `optimize [target]` | Fix | UI performance | [reference/optimize.md](reference/optimize.md) |
| `live` | Iterate | Pick elements in the browser, generate variants | [reference/live.md](reference/live.md) |

A redesign is not a separate command: any command run on an existing surface also loads `reference/redesign.md` (Setup step 5).

### Routing rules

1. **No argument:** make the menu context-aware. Setup already ran `context.mjs`; if it reported `NO_PRODUCT_MD` you are in init, so finish that. Otherwise run `node $SKILL_DIR/scripts/context-signals.mjs` once, read its JSON, and lead with the **2-3 highest-value next commands**, each with a one-line reason from the signals, then the full menu grouped by category. **Never auto-run a command.**
   - `setup.hasDesign` false and `setup.hasCode` true → `document`.
   - `critique.latest` is `null` → offer `/web-design critique <surface>`.
   - `critique.latest` with a low `score` or non-zero `p0` / `p1` → `polish`, or re-run `critique` if stale.
   - `git.changedFiles` pointing at one surface → scope `audit` or `polish` to those files.
   - `devServer.running` true → `live` is available; if false, don't lead with it.
   - Otherwise group by intent (build new / improve what's there / iterate visually), tailored to `setup.register`.

   **If `scan.targets` is non-empty, run `node $SKILL_DIR/scripts/detect.mjs --json <scan.targets joined by spaces>` once** (local detector, no network). Fold the hits into the picks: many quality / contrast hits → `audit` or `polish`; a specific slop family → its command (gradient text or eyebrows → `quieter` / `typeset`; flat or gray palette → `colorize`). If detect errors or is slow, skip it; never block the suggestion on it. Keep it to 2-3 picks with the exact command to type.
2. **First word matches a command:** load its reference and follow it. Everything after the command is the target.
3. **No command word, but the intent clearly maps to one** ("fix the spacing" → `layout`, "rewrite this error" → `clarify`, "colors feel flat" → `colorize`, "redesign this page" → `critique` then `craft` with redesign.md loaded): load that reference and proceed. If two could fit, ask once.
4. **No clear match:** general design invocation. Apply Setup, the Design process, the General rules and the loaded register reference, with the whole argument as context.

Sub-commands don't re-invoke `/web-design`; setup is already loaded. If the first word is `craft`, setup runs first and `reference/craft.md` owns the rest. If setup runs `init` as a blocker, finish init, refresh context, then resume the original command. `teach` is a deprecated alias for `init`.
