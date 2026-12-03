# Reference designs (DESIGN.md library)

From `awesome-design` (VoltAgent/awesome-design-md, MIT): 134 DESIGN.md files, each an analysis of a well-known product site's visual system. Library in `library/design-md/<brand>/DESIGN.md`; one-line summaries in `library/INDEX.md`.

## What a file contains

YAML front matter with tokens (`colors`, typography, spacing, radii, components) and a `description`, followed by prose on layout, rhythm, imagery and motion. Sizes vary (several hundred lines each); read only the files you pick.

The format is close to the DESIGN.md that `web-design`'s `document` command writes for a project, so a reference file and the project's own DESIGN.md can be compared section by section.

## When to use it

- **`web-design` `shape` asks for 2-3 named anchor references.** This library is where to find them, with concrete token values instead of adjectives.
- **The user says "like Linear / Stripe / Apple".** Read that file to understand what they mean, then design the principle, not the brand.
- **Comparing directions:** read 2-4 files in different lanes and contrast palette strategy, type, density and motion.
- **Calibrating a reflex:** if every candidate you'd pick is a dark dev-tool site, the second-order reflex check in `web-design` is warning you.

## How to use it

1. Scan `library/INDEX.md` (or `ls library/design-md/`) and shortlist 2-4 by lane, not by fame.
2. Read the shortlisted files. For each, note: color strategy (Restrained / Committed / Full / Drenched), type pairing and scale, density, radius system, how imagery is used, motion stance.
3. Extract the **principle** in one sentence per reference ("one saturated brand color reserved for actions on a white canvas").
4. Write the project's own tokens from the principles, through `web-design` (font procedure in `brand.md`, color strategy, scene sentence).

## Guardrails

- **Borrow principles, not identity.** Never reproduce a brand's logo, name, wordmark, product imagery, signature color pairing or distinctive layout so the result could be mistaken for that brand. Copying a well-known site's look for another business is trade-dress territory and misleading to visitors.
- **The upstream README invites "build me a page that looks like this".** Don't do that for a different brand. Doing it for the brand itself (its own site) is fine.
- **Fonts and colors in these files are the brands' choices.** Many are on `brand.md`'s reflex-reject list or are proprietary fonts; they don't carry over.
- **Files are third-party analyses,** not official brand guidelines. Some values may be approximate or outdated; one file even misspells its brand ("Stripi"). Treat tokens as descriptive.
- **Ten files have no `description`** in front matter (kraken, lamborghini, lovable, mastercard, runwayml, sanity, spotify, starbucks, tesla, theverge); their index line comes from the first paragraph.
- **Brand folders also hold a `README.md`** that only links to getdesign.md. Ignore it; the `DESIGN.md` is the content.
