---
name: web-design-references
description: Reference library for web design work - 134 DESIGN.md analyses of well-known product sites (Linear, Stripe, Apple, Vercel, Notion and more) for picking named anchor references, 10 preset color and font themes for slides, docs and quick artifacts, design token structure, a 2024-25 trend lexicon with verdicts, a WCAG 2.2 accessibility reference and a web performance checklist, plus a static HTML audit script. Use when choosing a visual direction or reference sites, theming a deck or document, setting up tokens, checking whether a trend is a good idea, or looking up an accessibility or performance rule. Works under the web-design skill.
license: MIT (awesome-design-md, claudedesignskills) and Apache-2.0 (theme-factory). See NOTICE.md.
---

# Web design library

Look-up material. The `web-design` skill runs the design process; this skill supplies references, presets and checklists. Where this library and `web-design` disagree, `web-design` wins; the user's brief beats both.

`SKILL_DIR` means the folder containing this file.

## Reference map

| Need | Go to |
|---|---|
| Named anchor references, "make it feel like X", comparing visual directions | `reference/reference-designs.md` → `library/INDEX.md` → `library/design-md/<brand>/DESIGN.md` |
| A ready theme for a deck, doc, report or quick artifact | `reference/themes.md` → `library/themes/` (+ `theme-showcase.pdf`) |
| Token structure, fluid type and space scales, light/dark token pattern | `reference/tokens.md` |
| "Is this trend a good idea?" (glass, mesh gradients, custom cursors, dark default...) | `reference/trends.md` |
| A WCAG 2.2 criterion, keyboard / dialog / live-region pattern, screen-reader test keys | `reference/accessibility.md` |
| Core Web Vitals, images, fonts, bundles, caching, monitoring | `reference/performance.md` |
| Quick static check of built HTML (alt, lang, headings, labels, meta, script loading) | `scripts/design_audit.py` |

## Rules for using the library

1. **References are for principles, not identity.** Never reproduce another brand's logo, name, imagery, signature colors or distinctive layout for a different business (`reference-designs.md` guardrails).
2. **Presets don't skip the process.** A theme or a reference site is a starting point; on a website it still goes through `web-design` (color strategy, scene sentence, `brand.md` fonts, contrast).
3. **Check contrast with numbers.** Use the measured tables in `themes.md`; measure anything new.
4. **Trends carry verdicts.** Read the verdict before using one.

## Audit script

```bash
python3 $SKILL_DIR/scripts/design_audit.py --file dist/index.html            # print report
python3 $SKILL_DIR/scripts/design_audit.py --file dist/index.html --report audit.txt
```

Python 3, standard library only. Runs on built HTML (for example an Astro `dist/` page), one file at a time; regex-based, so treat it as a first pass. It complements `web-design`'s `detect.mjs` (which finds design anti-patterns in source); it does not replace `web-design` `audit`.

Known limits: it warns when no image is lazy-loaded, but the LCP (hero) image must **not** be lazy (`performance.md`); its "score" is a rough count, not a standard.
