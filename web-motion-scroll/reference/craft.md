# Scroll-craft production (journey → grammar → score)

Use this flow for cinematic marketing / scrollytelling landings. For a GSAP-only section inside an existing site, skip to `scrolltrigger.md`. Copy `engine/scrollcraft.js` + `engine/scrollcraft.css` into the build; theme with tokens; **never edit the engine** for bespoke behaviour (page-local JS instead).

Bootstrap once: `node scripts/doctor.mjs`, then `node scripts/workspace.mjs --ensure`.

## What this is not

Not "one flythrough video with text on top." That produces identical sites: clay diorama, centred copy, `01 / 06` counters, "scroll to explore" nudges. Five sections that behave identically are one section five times.

Spine rules:

1. **Variety is the product.** ≥ four device families; never the same family twice in a row (`devices.md`).
2. **Photographic world unless the brand is illustrated** (`worlds.md`). Soft clay diorama banned as default.
3. **No continuous chain by default.** Chain / worldflight only when the brief is literally one continuous journey (`worldflight.md`).
4. **A different world is not a different page.** Structure (grammar) is a separate axis (`uniqueness` below).

Dimensional layering is a **baseline for premium marketing heroes** (`hero-depth.md`).

## Step 0: Brief

Interview (or explicit creative delegation). Eight topics in one pass; write `<workspace>/builds/<name>/BRIEF.md`:

1. Vibe in 3–5 words + up to three non-site references
2. Scroll journey section by section, in their words
3. Energy curve (calm vs intense)
4. Feeling curve + **one** rememberable peak (`feel.md`)
5. One thing no site they have seen does (signature seed)
6. Aesthetic range (brutalist → premium-minimal; their call)
7. One unbroken world **or** distinct scenes
8. Existing assets (footage, photos, brand kit)

BRIEF.md must include: feeling curve (emotion + on-screen cause per act), the peak as a tell-a-friend sentence, completed "It's the site where ___", and any authored silence.

## Step 1: Journey

Four to seven beats (what the visitor knows/feels), not a feature list. Sections serve beats; cut sections that serve none. Resolve journey before generating assets.

## Step 2: Grammar, signature, fingerprint, then score

### Grammars (pick one; do not blend)

| Grammar | Feels like | Hard bans (summary) |
|---|---|---|
| Filmic one-shot | Continuous film | Visible chapter chrome; burden of proof (default drift) |
| Chaptered editorial | Turning pages | Continuous drift; full-bleed scrub hero; magnetic CTA |
| Live surface | Operating the product | Marketing chrome, fake dashboards |
| Continuous world | One space | Requires worldflight; no act blocks |
| Typographic poster | Scale of type | Photographic scrub as spine |
| Gallery / catalog | Walking a room | Argument-shaped pin type acts; persuasion labels |
| Split stage | Balance tipping | Full-bleed before resolve; magnet/spotlight |
| Rhythmic cutlist | Hard cuts | `pin`, long dwell; hold peak in fixed chrome instead |

Full constraints, examples and the fingerprint gate: `uniqueness.md`. Honor each grammar's forbids when scoring.

### Signature move

One bespoke interaction that exists on **this** site alone (not a kit parameter retune). Examples that count: persistent scroll-as-playhead trace rail; wordmark letters the pointer can pull apart; SVG that draws from `--sc-p`; running receipt of real numbers; one control that regrades the whole page. Recoloured spotlight / tilt=9 / third scrub do **not** count.

### Fingerprint gate

Read `<workspace>/FINGERPRINTS.md`. Differ from **every** existing row on ≥ 4 of 6 dimensions: grammar, nav, hero device, act-sequence shape, close pattern, signature move. Fail → change the plan, not the log. Template: `templates/FINGERPRINTS.md`.

### Feeling curve (before the score table)

One line per act: emotion, then cause. Adjacent acts with the same feeling → cut one. Name **one** peak; give it the asset budget, silence before it, and the largest scroll span. Ending must **resolve** (not fade into an empty footer).

Peak-end rule: people remember the peak and the ending.

Embodiment (pointer parallax on the world, dwell detail, velocity-shaped intensity): one or two per page; gate to fine pointer; off under reduced motion. Custom cursors remain banned (`web-design`).

### Score table

| Beat | Device | Why |
|---|---|---|

Checks: grammar bans hold; ≥4 device families; no family twice in a row; ≤2 scrub acts; peak has largest span; no filler length to hit 8–14vh (that band is a pacing reference, not a quota). Avoid the 6–7 acts × 13.6–13.8vh fingerprint band from early builds.

## Step 3: Assets

Prefer supplied photography. Generation via kie.ai is **paid opt-in only** (`assets.md`). Encode for scrubbing (`scripts/encode.sh`). Layer the hero (`hero-depth.md`, `devices.md` parallax).

## Step 4: Build

Real semantic HTML from `templates/template.html`. Devices in `devices.md`. Taste floor in `taste.md`. Theme tokens:

```css
:root {
  --sc-canvas: #0A0806; --sc-surface: #16110E;
  --sc-ink: #F5EBDD; --sc-ink-soft: #A2968A;
  --sc-accent: #FF5A3D; --sc-accent-ink: #15110F;
  --sc-font-display: /* brand.md procedure */, system-ui, sans-serif;
  --sc-font-text: /* brand.md procedure */, system-ui, sans-serif;
}
```

## Step 5: Verify

`verify.md` + approved collection evidence gate. Shoot desktop / mobile / reduced-motion contact sheets. Feel-check cold against BRIEF.md. Say what a green harness does **not** cover (real phone).

## Hard refuse list (ship blockers)

No clay default; no scroll cue / mouse icon; no `01/06` counters; no eyebrow on every heading; no em dash in visible copy; vary copy anchors; no generating before brief; one engineered peak; ending resolves; fingerprint ≥4/6; no engine forks for bespoke; no full-frame dark overlay (scrim where text sits); no text baked into images; no invented stats; `transform`/`opacity`/`clip-path` only; no gradient text / neon glow; no autoplaying audio on scrub clips; run verify before claiming done.

## Approved collection principles (condensed; full standard in `approved-collection.md`)

Research the real brand before art direction. Write a layer contract for the first viewport. Choose rendering method for the subject (HTML/CSS alpha vs real 3D vs video). Generate for compositing and inspect alpha. Give the whole page specific navigation and ending. Art-direct mobile separately. Require visual + functional evidence before delivery (forms, reduced motion, package root).
