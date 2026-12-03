# Section comps: generating website design references

Merged from `imagegen-frontend-web` (Leonxlnx/taste-skill, MIT) plus the shared variation engine of `image-to-code`. Changes marked **[merged]**; full list in `MERGE-LOG.md`.

Generates horizontal design-reference images of website sections that a developer or coding model can build from. Runs inside `web-design`'s image flow (`codex.md`), never instead of it.

---

## 1. Two phases [merged]

The source generated one image per section immediately (6-12 images). `web-design` `codex.md` first asks for 1-3 directional mocks and an approval. Combined:

| Phase | When | What to generate | Gate |
|---|---|---|---|
| **A. Direction mocks** | `codex.md` Step C, after the palette is confirmed | 1-3 mocks that differ in *structure* (composition, hierarchy, density), each showing the hero plus enough of the second fold to establish the system | Stop. User approves one direction or delegates (`codex.md` Step D). |
| **B. Section comps** | After a direction is approved | One horizontal image **per section** of the approved direction, for extraction and build (`image-to-code.md`) | Show the set and get a light confirm ("these match the approved direction?") before analysis. Fix drift first. |

**Phase B is on by default.** Building a multi-section page from one hero mock is how designs drift. Exceptions:
- **Single-section request:** skip; the approved Phase A mock is the comp.
- **Explicit opt-out:** the user says to build from the approved direction mock. Note in the handoff that later sections are inferred.
- **Small brief:** a thinned set (hero plus the few key sections) is fine; say which sections were left to inference.

Never skip Phase B silently.

## 2. Section count and format (Phase B)

- **One section = one image.** Never combine sections into one frame; never one tall whole-page image; never a collage replacing several sections.
- Section count, in this order: (1) what the user asked for; (2) the page's real section list from the shape brief; (3) only if neither exists, these counts: landing page 6, product page 6, portfolio 6, full site / marketing site 8. Section 6 packs say *which* sections to use for a given count; the shape brief's list still wins over both.
- Announce the plan ("Generating 6 section comps, one per section") and label each ("Section 2 of 6: Proof").
- If the tool renders one image per call, generate them sequentially until the set is complete. Don't stop early.
- Format: horizontal. Hero 16:9 or 21:9; content sections 16:10 or 16:9; 21:9 for very wide, sparse sections.
- Text in the image must be large enough to read; if it isn't, regenerate (`image-to-code.md` Section 3).

## 3. Dials

Reuse `web-design`'s three dials (`taste-rules.md` Section 2: `DESIGN_VARIANCE`, `MOTION_INTENSITY`, `VISUAL_DENSITY`) and add four that only matter for generated comps. **[merged]** The source's `LAYOUT_VARIATION` folds into `DESIGN_VARIANCE` and `SPACING_GENEROSITY` into `VISUAL_DENSITY` (inverse).

| Dial | Default | Meaning |
|---|---|---|
| `ART_DIRECTION` | 8 | 1 safe commercial → 10 bold creative statement |
| `IMPLEMENTATION_CLARITY` | 9 | 1 loose moodboard → 10 very codeable reference |
| `IMAGE_USAGE_PRIORITY` | 9 | 1 mostly typographic → 10 strongly image-led |
| `CONVERSION_DISCIPLINE` | 8 | 1 pure art → 10 clear funnel with premium design |

The brief overrides every default. "Clean" lowers density and raises clarity; "crazy creative" raises variance and art direction; "premium SaaS" keeps clarity high and art direction controlled; "editorial" allows stronger type and more asymmetry.

### Brief → direction bias

| Brief says | Hero scale | Background modes | Gradients | Composition |
|---|---|---|---|---|
| minimalist, clean, typography-only, Swiss, ultra simple | Mini minimalist | solid, subtle texture, at most one color-blocked diptych | none, or the softest tonal | stacked center, big negative space; full-bleed rule suspended |
| editorial, magazine, art-directed, fashion | Mid editorial or giant statement | editorial side-image, duotone, graded photo | subtle tonal only | off-grid offset, asymmetric pulls |
| cinematic, atmospheric, premium, luxury, bold | Giant statement | full-bleed image with tonal overlay, radial vignette + product, micro-noise gradient | cinematic, palette-matched | bottom-left over image, centered low, image-as-canvas |
| SaaS, product, dashboard, fintech, infra | Mid editorial | solid + inline asset, flat block + detail crop | very subtle, palette-matched | clear product framing |
| agency, studio, portfolio | Giant statement or mini minimalist (decide) | vary boldly | editorial washes | off-grid, poster-like |
| e-commerce, shop, product page | Mid editorial, product-led | full-bleed product photo, vignette + crop | never competing with product | product-led, unmistakable CTA |

Never force atmosphere onto a brief asking for restraint; never strip it from a brief asking for atmosphere.

---

## 4. Variation engine

Choose one option per category from the brief and commit. Don't mash everything together. These are menus to choose from deliberately, not dice to roll.

**Theme paradigm** (one) **[merged]**
1. Light: true off-white (chroma 0 or toward the brand hue) or white, sharp dark text. The source's "cream / paper" light mode is replaced: `web-design` bans the cream band as a default.
2. Dark: charcoal, graphite, zinc; glow only when justified.
3. Bold studio solid: one strong controlled color field (oxblood, royal blue, forest, vermilion, emerald) with crisp contrasting UI.
4. Quiet premium neutral: stone, smoke, cool or brand-tinted grays. **[merged]** The source's "bone, sand, taupe" sits in the cream band; avoid unless the brand calls for it.

Final color decisions come from the confirmed palette (`codex.md` Step B). The paradigm describes how the palette is deployed.

**Background character** (one): subtle technical grid or dot field · solid field with soft ambient depth · full-bleed cinematic imagery with contrast control · tactile paper or material surface.

**Typography character** (one): clean grotesk · refined grotesk · expressive display · compressed statement · editorial serif + sans · Swiss rational. **[merged]** Actual fonts come from `brand.md`; the source's "Satoshi-like / Neue-Montreal-like / Clash-like / Monument-like" are style descriptions for the image prompt only.

**Hero architecture** (one): cinematic centered minimalist · asymmetric split · floating polaroid scatter · inline typography behemoth · editorial offset · massive image-first with restrained text.

**Section system** (one dominant): modular bento rhythm · alternating editorial blocks · poster-like stacked storytelling · gallery-led cadence · Swiss grid discipline · asymmetric premium marketing flow.

**Signature components** (exactly 4): diagonal staggered square masonry · 3D cascading card deck · hover-accordion slice layout · gapless bento grid · brand marquee strip (max one per page, `taste-rules.md`) · turning polaroid arc · vertical rhythm lines · off-grid editorial layout · product UI panel stack (real product UI only) · split testimonial quote wall · layered image crop frames · metrics strip (**[merged]** real data only; the hero-metric template stays banned).

**Motion-implied language** (exactly 2): scrubbing text reveal · pinned narrative section · parallax image drift · smooth accordion expansion · cinematic fade-through · staggered float-up (**[merged]** for one group, not every section: the uniform entrance is a tell). These are cues the static image implies, not code.

**Narrative spine** (one, threads through visuals and short copy): artifact / collectible · journey · precision instrument · living system · stage / spotlight · archive / dossier.

**Second-read moment** (exactly one across the page): an asymmetric bleed that keeps hierarchy · one oversized punctuation mark or numeral serving structure · one unexpected material switch · a narrow vertical side-rail note · a macro crop carrying the brand color. It must help scan order or brand recall.

### Per-section choices

**Composition anchor** (one per section; at least 3 different across the site; never the same anchor more than 2 sections in a row):
centered statement · top-left lead with support bottom-right · bottom-left text over background image · bottom-right CTA cluster · left-third caption + right two-thirds visual (classic: sparingly, never twice in a row) · right-third caption + left two-thirds visual · centered low (text in lower 40% over image) · off-grid editorial offset · stacked center · image-as-canvas with text in a clean safe area.

**Hero composition bias:** left-text / right-image is the most overused AI hero. Before drawing it, ask "am I picking this from habit?" Prefer another anchor unless the brand truly needs the classic.

**Background mode** (one per section; never the same more than 3 sections in a row): solid + inline asset · subtle texture / paper / grid · full-bleed image with tonal overlay · editorial side-image (50/50, 60/40, 40/60) · image as the whole visual with text in a safe area · flat color block + small detail crop · cinematic tonal gradient (palette-matched, low chroma) · atmospheric graded photo · duotone image · soft radial vignette + product crop · micro-noise gradient over solid · color-blocked diptych.

Non-minimalist briefs: at least one full-bleed (or duotone / atmospheric) background and at least one mini minimalist section. Minimalist briefs: suspended.

**CTA variation:** classic primary · outline / ghost · underlined inline link · full-width banner · oversized headline + small CTA hint · CTA as caption under a visual. Vary at least once; the primary action stays unmistakable. **[merged]** One label per intent across the page (`taste-rules.md`: no duplicate CTA intent).

**Hero scale** (one per page): giant statement · mid editorial · mini minimalist (confident restraint, not weakness).

---

## 5. Content of every comp

Each image must make these readable: layout, section hierarchy, spacing, type scale, rhythm, CTA priority, component styling, image treatment, the overall system. Default to real section comps, not mood art.

### Hero
- Clean opening scene; one focal point; nothing crowding the first viewport; readable on a small laptop.
- **Headline ≤ 2 lines at desktop** (`taste-rules.md` hard rule), about 5-10 words; subtext ≤ 20 words; ≤ 4 hero text elements. **[merged]** The sources allowed up to 3 lines; the `web-design` cap wins.
- No pills, fake stats, badges, tiny logos, pseudo-system labels ("00 orchestration layer") in the hero.
- Type: tight tracking, controlled line count, strong scale contrast; no gradient text, no 6-line headings.
- Restraint: no giant meaningless outline numbers, cheap SVG filler, AI blobs or orb clutter. Use type, image crops, layout tension, materials, framing.

### Imagery
Images are a core material, not decoration: art-directed photography, product imagery, editorial crops, framed panels, layered compositions. Several sections in a multi-section page carry imagery. Avoid tiny thumbnails, decorative images with no structural role, one image followed by a text-only page, fake UI panels instead of real visual variety, irrelevant scenery and stock clichés. Use at least two distinct crop types across the set (macro + contextual, portrait + widescreen).

Place images in fixed, repeatable frames: consistent aspect ratios, consistent radius, stable proportions across similar modules.

### Color and material
- One palette across every image: primary, secondary, a sparing accent, a neutral scale. Section mood shifts reuse it; no theme swap per section.
- Full-bleed images match the palette tonally and get overlays that keep text readable.
- Gradients allowed when low-chroma, palette-matched, tonal, vignette or noise-textured. Banned: rainbow / mesh blobs, purple-to-blue "AI", pink-to-orange "creator", neon edges and halos, gradient text, gradients fighting imagery.
- Materials (paper, brushed metal, matte, soft blur depth, editorial photo treatment) where appropriate. **[merged]** Glass only per `web-design-styles` `glass.md` (navigation layer, overlays, controls over media).
- Don't retreat to plain white by default when the brief asks for atmosphere.

### Density and rhythm
Breathable pages; slightly more space between sections than a default; even, controlled cadence; denser sections separated by calmer ones. Vary density, image-to-text ratio, alignment, scale and background intensity between sections, but keep the page coherent. Vary foreground/background intensity at least twice across the set (lighter, richer, calmer). Mix large art-directed sections, medium editorial blocks and mini minimalist sections.

### Conversion
Every section has a job (hook, proof, educate, convert). The hero shows value in seconds with one obvious next action; proof feels earned; pricing / CTA sections are decisive; the last section closes with one strong CTA plus a trust cue. Charts only when the business needs them (analytics, pricing, infra); otherwise human proof (quotes, real workflows). Steer palette and type temperament to the named industry or region. Imply sane mobile stacking and tappable sizes even in desktop comps.

### Anti-slop (on top of `web-design` bans)
- Layout: endless centered sections, identical card rows, cloned left-text/right-image blocks, lifeless symmetry, fake complexity, purposeless empty space, cards inside cards, giant rounded wrappers around every section.
- Visual: purple/blue AI gradients, glowing edges, floating spheres, stacked glass, random futuristic details, noise hiding the layout.
- Type: giant heading with weak tiny subcopy, too many font moods, awkward breaks, all-caps everywhere, gradient headlines.
- Content: unleash, elevate, revolutionize, next-gen, seamless, powerful solution, transformative platform; fake brands (Acme, Nexus, Flowbit, Quantumly, NovaCore); pseudo-enterprise jargon.
- Density: over-packed sections, card overload, tiny gaps between major sections.
- Marquee / carousel: endless strips of the same logos, unreadable "trusted by" tickers, decorative carousel dots.
- Data: three identical stat columns ("99% satisfaction") unless KPIs were asked for; fake dashboards.

---

## 6. Section packs (fallbacks)

| Pack | Sections |
|---|---|
| 4 | Hero · Features · Social proof · CTA |
| 8 | Hero · Trust bar · Features · Product showcase · Benefits / use cases · Testimonials · Pricing · CTA |
| 12 | Hero · Trust bar · Feature grid · Product preview · Problem / solution · Benefits · Workflow · Proof / integrations · Testimonials · Pricing · FAQ · CTA + footer |

These packs name sections for a count from Section 2 step (3). The shape brief's real section list wins over any pack.

## 7. Consistency across the set

Same across all images: brand world, type scale logic, spacing discipline, CTA family, icon and illustration mood, image treatment (grade, framing, materials), radius language, tonal voice. Allowed to vary: composition anchor, background mode, section size and density, where the second-read moment sits. If a viewer flipping through can't recognize one brand, it's over-varied.

## 8. Clarity check (before showing the set)

1. Hierarchy obvious? Hero clean? Readable on a small laptop?
2. Distinctive and free of AI tells? Premium rather than template-like?
3. Could someone code from it?
4. One brand across every image; one palette?
5. Imagery used strongly and varied (not one repeated crop)?
6. Page breathes; section spacing even and controlled?
7. Exactly one second-read moment; concept spine visible?
8. Composition anchors and background modes varied within the repeat limits?
9. Hero scale chosen and executed cleanly; hero not the reflexive left/right split?
10. Clear conversion path (hook, proof, action)?
11. Every image horizontal, one section each, count equal to the section count?

If any answer is no, fix it before showing. If the count is short, generate the missing sections.

## 9. Example readings

- **"Hero for an AI startup":** Phase A: 2-3 hero mocks (for example mid editorial with bottom-left text over a full-bleed product image with dark tonal overlay; giant statement stacked center; image-as-canvas). Outline CTA plus a small hint. No dashboard spam, no purple glow.
- **"8 sections for a fintech site":** Phase A mocks first; after approval, 8 section comps. Mid editorial hero (trust-driven); anchors varied (centered low, right-third caption, bottom-left over a chart visual, stacked center for the closing CTA); one full-bleed image section; one palette (ink, off-white, one brand accent).
- **"Creative agency, 12 sections":** decisive hero scale (giant or mini); off-grid composition 2-3 times; full-bleed at hero and showcase; editorial side-images at case studies; closing section mini minimalist with one action.
