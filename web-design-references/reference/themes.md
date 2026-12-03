# Preset themes (theme-factory)

From Anthropic's `theme-factory` skill (Apache-2.0): 10 preset color + font themes, a visual showcase (`library/themes/theme-showcase.pdf`), and a process for applying or inventing a theme. Theme files: `library/themes/<name>.md`.

## Where these fit

theme-factory was written for **slides, documents, reports and quick artifacts.** That's still its best use.

For **websites**, a preset palette chosen from a "Best used for" list is the first-order category reflex `web-design` warns about (category → palette). Use a preset on a website only as a starting point the user picked, then run it through `web-design` (color strategy, scene sentence, contrast) and choose fonts with `brand.md`. **[merged]**

The fonts in these themes (DejaVu Sans / Serif, FreeSans / FreeSerif) are system fonts chosen so documents render on servers. They are not web font choices.

## Process

1. **Show the options:** share `library/themes/theme-showcase.pdf` (view only, don't edit it), or the table below.
2. **Ask** which theme to use.
3. **Wait** for an explicit choice.
4. **Apply** the theme's colors and fonts consistently across the whole artifact, using only the safe text pairs below.

### Custom theme
When none fit, make one from the user's inputs in the same shape: a name describing the mood, 4 colors with roles, a header and body font, and "best used for". Show it for approval before applying. For a website, build it through `web-design` instead.

## The ten themes, with checked text pairs

**[merged]** The source never checked contrast. Measured WCAG ratios between each theme's own colors:

| Theme | Colors (role) | Fonts (header / body) | Safe for body text (≥ 4.5:1) | Large text / non-text only (3-4.5:1) |
|---|---|---|---|---|
| Arctic Frost | `#d4e4f7` ice, `#4a6fa5` steel (accent), `#c0c0c0` silver, `#fafafa` white | DejaVu Sans Bold / DejaVu Sans | steel on `#fafafa` 4.9 | `#d4e4f7` with steel 4.0 |
| Botanical Garden | `#4a7c59` fern, `#f9a620` marigold, `#b7472a` terracotta, `#f5f3ed` cream | DejaVu Serif Bold / DejaVu Sans | terracotta on cream 4.8 | fern on cream 4.4 |
| Desert Rose | `#d4a5a5` dusty rose, `#b87d6d` clay, `#e8d5c4` sand, `#5d2e46` burgundy | FreeSans Bold / FreeSans | burgundy on sand 7.6, on dusty rose 5.0 | clay with burgundy 3.2 |
| Forest Canopy | `#2d4a2b` forest, `#7d8471` sage, `#a4ac86` olive, `#faf9f6` ivory | FreeSerif Bold / FreeSans | forest on ivory 9.4 | forest on olive 4.2; sage on ivory 3.7 |
| Golden Hour | `#f4a900` mustard, `#c1666b` terracotta, `#d4b896` beige, `#4a403a` chocolate | FreeSans Bold / FreeSans | mustard or beige with chocolate 5.0 / 5.3 | none |
| Midnight Galaxy | `#2b1e3e` purple, `#4a4e8f` cosmic blue, `#a490c2` lavender, `#e6e6fa` silver | FreeSans Bold / FreeSans | silver on purple 12.6, on cosmic blue 6.1; lavender on purple 5.4 | none |
| Modern Minimalist | `#36454f` charcoal, `#708090` slate, `#d3d3d3` light gray, `#ffffff` white | DejaVu Sans Bold / DejaVu Sans | charcoal on white 9.9, on light gray 6.6 | slate on white 4.1 (fails body) |
| Ocean Depths | `#1a2332` navy, `#2d8b8b` teal, `#a8dadc` seafoam, `#f1faee` cream | DejaVu Sans Bold / DejaVu Sans | cream on navy 14.8; seafoam on navy 10.3 | teal on navy 3.9; teal on cream 3.8 |
| Sunset Boulevard | `#e76f51` burnt orange, `#f4a261` coral, `#e9c46a` sand, `#264653` dark teal | DejaVu Serif Bold / DejaVu Sans | sand on dark teal 6.0; coral on dark teal 4.9 | burnt orange with dark teal 3.3 |
| Tech Innovation | `#0066ff` electric blue, `#00ffff` cyan, `#1e1e1e` dark gray, `#ffffff` white | DejaVu Sans Bold / DejaVu Sans | white on dark gray 16.7; cyan on dark gray 13.3; blue on white 4.8 | blue on dark gray 3.4 |

Notes:
- **Sunset Boulevard:** the source names `#264653` "Deep Purple"; it is a dark teal.
- **Best used for** (from the sources): Arctic Frost healthcare, clean tech; Botanical Garden food, natural products; Desert Rose fashion, beauty, weddings; Forest Canopy sustainability, outdoor; Golden Hour restaurants, hospitality; Midnight Galaxy entertainment, gaming, nightlife; Modern Minimalist tech, architecture, data viz; Ocean Depths corporate, finance, consulting; Sunset Boulevard creative pitches, events; Tech Innovation startups, software launches.

## Web caveats per theme [merged]

If a preset is carried onto a website, these conflict with `web-design` and need a decision:
- **Cream / ivory backgrounds** (Botanical `#f5f3ed`, Forest `#faf9f6`, Golden Hour beige): inside the cream band `web-design` bans as a default.
- **Midnight Galaxy:** the purple/lavender family is the "Lila rule" AI default unless the brand is purple.
- **Tech Innovation:** pure cyan `#00ffff` on dark reads as neon, banned by default.
- **Golden Hour / Botanical:** terracotta accents near the "warm clay" AI cluster.
