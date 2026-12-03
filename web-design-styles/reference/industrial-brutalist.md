# Style: industrial brutalism

Merged from `industrial-brutalist-ui` (Leonxlnx/taste-skill `skills/brutalist-skill`, MIT). Rewritten to sit under the `web-design` skill. Changes from the source are marked **[merged]** and logged in `MERGE-LOG.md`.

**What it is:** raw, mechanical interfaces that fuse mid-century Swiss typographic print with industrial manuals and aerospace / military terminal displays. Rigid visible grids, extreme type-scale contrast, a strictly utilitarian palette, and simulated analog degradation.

**Fits:** data-heavy dashboards, developer and infrastructure tools, technical portfolios, editorial or archival sites that should feel like declassified blueprints, music and culture brands with a hard edge.
**Wrong for:** trust-first services, consumer wellness, hospitality, anything that must feel warm or approachable.

**Lane warning:** `web-design` (`brand.md`) and frontend-design both list this family (broadsheet hairlines, zero radius, mono labels) as a saturated AI default. Choose it only when the brand is genuinely technical, archival or industrial, and say why in the brief.

---

## 1. Pick ONE mode per project

Never alternate or mix the two modes, and never mix light and dark substrates in one interface.

### Mode A: Swiss industrial print (light)
1960s corporate identity systems and heavy-machinery blueprints. High-contrast light substrate, heavy sans display type, unforgiving visible grid lines, aggressive asymmetric negative space, oversized numerals or letterforms that bleed off the viewport, hazard red as the one accent.

### Mode B: tactical telemetry / CRT terminal (dark)
Classified databases, legacy mainframes, aerospace HUDs. Dark only, high-density tabular data, monospace dominance, technical framing devices (brackets, crosshairs), simulated hardware limits (phosphor glow, scanlines, low bit depth).

---

## 2. Typography

Type is the structure and most of the decoration. Imagery is secondary.

**Font choice [merged]:** `brand.md`'s reject list includes several of this genre's reflex fonts (Inter, IBM Plex Mono, Space Mono, Playfair Display). `brand.md` allows a lane's native fonts only when the brief literally requires that lane; even then, try the non-reflex options first.

### 2.1 Macro type (structural headers)
- Neo-grotesque / heavy sans. Candidates: Neue Haas Grotesk Black, Archivo Black, Monument Extended, Roboto Flex at heavy weights.
- **Scale [merged]:** `web-design` caps display at 6rem. This style may exceed it **only** for display elements of ≤ 3 words or a numeral, set as a graphic: `clamp(4rem, 10vw, 15rem)`. Overflow testing at every breakpoint is mandatory, and the real `<h1>` must stay readable on mobile.
- **Tracking [merged]:** the source asked for -0.03em to -0.06em. Keep `web-design`'s floor of -0.04em; go tighter only on heavy uppercase where a screenshot proves letters don't touch.
- **Leading:** 0.85-0.95 (uppercase, so no descenders to clip).
- **Case:** uppercase for structural headers.

### 2.2 Micro type (data and telemetry)
- Monospace or technical sans. Candidates: JetBrains Mono, VT323, Courier Prime (plus the reflex fonts above only when the lane requires them).
- Fixed and small (0.7-0.875rem), tracking 0.05-0.1em, leading 1.2-1.4.
- Uppercase for metadata, navigation, unit IDs and coordinates (short labels). **[merged]** Running body copy stays sentence case (`web-design`: no all-caps body). Small text still passes 4.5:1.

### 2.3 Textural contrast (optional, rare)
A high-contrast serif used very sparingly and degraded (halftone, 1-bit dither) for texture against the clean sans. Rasterize it as an image with alt text, or keep real text with a filter; never ship the meaning only inside an image.

---

## 3. Color

Uncompromising. No gradients, no soft drop shadows, no translucency. Colors imitate physical media or primitive emissive displays.

### Mode A (light)
- **Substrate:** matte unbleached paper. **[merged]** The source's `#F4F4F0` / `#EAE8E3` drift into `web-design`'s banned cream band; prefer a chroma-0 newsprint gray, or tint toward the brand hue.
- **Ink:** near-black carbon (`#050505` to `#111111`); a deliberate choice per `web-design` Color.
- **Accent:** hazard red (`#E61919` or `#FF2A2A`), the ONLY accent. Strike-throughs, thick structural rules, vital data highlights.

### Mode B (dark)
- **Substrate:** deactivated CRT (`#0A0A0A` or `#121212`).
- **Foreground:** white phosphor (`#EAEAEA`).
- **Accent:** the same hazard red, same rules.
- **Terminal green (`#4AF626`), optional:** at most ONE element (one status indicator or one readout). Never general text. Omit if it has no clear job.

**Measured contrast [merged]** (the source didn't check):

| Pair | Ratio | Use |
|---|---|---|
| `#E61919` on `#F4F4F0` paper | 4.22:1 | large text, rules, strike-throughs only |
| `#FF2A2A` on `#F4F4F0` paper | 3.39:1 | large text and non-text only |
| `#E61919` on `#0A0A0A` | 4.26:1 | large text only |
| `#FF2A2A` on `#0A0A0A` | 5.30:1 | any text |
| `#EAEAEA` on `#121212` | 15.6:1 | body |
| `#4AF626` on `#0A0A0A` | 13.7:1 | the one green readout |

Small red text in Mode A needs a darker red (check it reaches 4.5:1) or stays ink-colored with a red rule beside it.

---

## 4. Layout

Mathematically engineered, visibly compartmentalized.
- **Blueprint grid:** strict CSS Grid; elements anchor to tracks and intersections, nothing floats.
- **Visible compartments:** 1-2px solid borders around information zones; full-width horizontal rules between operational units.
- **Bimodal density:** tight clusters of monospace metadata against large fields of negative space framing the macro type.
- **Geometry:** zero border-radius everywhere (this is the style's shape lock).
- **Mobile:** the grid collapses to a single column below 768px; keep compartment rules, drop decorative bleeds that cause horizontal scroll.

---

## 5. Components and symbols

- **ASCII framing:** `[ DELIVERY SYSTEMS ]`, `< RE-IND >`; directional marks `>>>`, `///`. Decorative glyphs get `aria-hidden="true"` or live in CSS `content`, so screen readers don't read them.
- **Crosshairs (`+`) at grid intersections:** **[merged]** only where they mark the real grid (`taste-rules.md` bans decorative crosshair lines).
- **Barcode stripes and thick warning stripes:** allowed as dividers.
- **Legal marks [merged]:** the source used ®, © and ™ as decorative geometry. Don't: those marks make legal claims. Use them only where the claim is true.
- **Telemetry strings [merged]:** the source used randomized data (`REV 2.6`, `UNIT / D-01`) "to simulate activity". `web-design` bans fake data and fake version labels. Labels must carry real information (real section IDs, real dates, real counts) or be omitted.
- **Semantic markup:** use `<data>`, `<samp>`, `<kbd>`, `<output>`, `<dl>`, `<table>` where the content is genuinely data.

---

## 6. Texture and post-processing

All optional; all must leave text contrast intact.
- **Halftone / 1-bit dither** for images or the rare serif: pre-process the asset, or overlay an SVG dot pattern with `mix-blend-mode: multiply`.
- **CRT scanlines (Mode B):** `repeating-linear-gradient(0deg, transparent 0 2px, rgba(0,0,0,0.1) 2px 4px)` on a fixed, `pointer-events: none` layer, never on scrolling containers (`web-design` performance rule).
- **Mechanical noise:** one global low-opacity SVG noise layer, fixed and `pointer-events: none`.
- **Phosphor glow (Mode B):** a faint `text-shadow` in the foreground color on large readouts only.
- Under `prefers-reduced-motion`, anything that flickers or scrolls (animated scanlines, glitch) stops. Avoid flashing entirely (WCAG 2.3.1: nothing flashes more than 3 times a second).

---

## 7. Engineering

1. **Grid lines without border math:** `display: grid; gap: 1px;` with the parent background in the line color and children in the substrate color gives razor-thin, perfect dividers.
2. **Fluid macro type:** `clamp()` for display sizes only; body and micro type use fixed rem steps.
3. **Motion [added]:** the source gave no motion guidance. Mechanical, not floaty. Instant or short linear-stepped state changes (`steps()`), typewriter reveals for one readout at most, no springs or soft fades. **[merged]** `web-design` bans `linear` easing for UI transitions; a deliberate `steps()` timing is the stylistic exception here, and still respects reduced motion.
4. Finish with `web-design` pre-flight. Note: this style deliberately breaks the 6rem ceiling and the tracking floor only as described above; every other check applies.
