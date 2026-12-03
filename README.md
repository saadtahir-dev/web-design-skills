# web-design-skills

Nine agent skills for designing and building websites that don't look AI-generated: design direction and quality rules, visual styles, reference designs, image-first mockups, interface and scroll motion, motion performance, animation libraries and 3D.

They follow the [Agent Skills](https://agentskills.io/specification) format (`SKILL.md` + reference files), so they work in Claude Code, Codex, Cursor and other harnesses that read skills.

## Why

Popular design and animation skills overlap and contradict each other: one bans eyebrow labels, another requires one above every heading; one says "no bounce", another ships overshoot easing as the default. Installed together, they cancel out. This collection merges more than 40 of them into nine skills with one set of rules. Every conflict, what was kept, and what was dropped is written down in each skill's `MERGE-LOG.md`.

## The skills

| Skill | What it does |
|---|---|
| [`web-design`](web-design/) | **Core.** Design process and quality rules for websites and app UI: brief and direction, typography, color, layout, copy, states, accessibility, redesign audits. 23 commands: `/web-design craft`, `shape`, `critique`, `audit`, `polish`, `typeset`, `colorize`, `animate`, `live` and more. |
| [`web-design-styles`](web-design-styles/) | Named styles: editorial minimalism, industrial brutalism, glass as a material |
| [`web-design-references`](web-design-references/) | 134 DESIGN.md analyses of well-known sites, 10 preset themes, design tokens, trend verdicts, WCAG 2.2 and performance references, HTML audit script |
| [`web-design-mockups`](web-design-mockups/) | Image-first comps, image-to-code, brand-kit boards (needs a harness with native image generation) |
| [`web-motion-ui`](web-motion-ui/) | Interface motion: when to animate, UI transitions, gestures and springs, micro-interaction catalog, motion review |
| [`web-motion-scroll`](web-motion-scroll/) | GSAP and ScrollTrigger, smooth scroll, and the scroll-craft engine for cinematic scroll pages |
| [`web-motion-performance`](web-motion-performance/) | Tiered reduced motion, compositor-only animation, GSAP performance |
| [`web-motion-libraries`](web-motion-libraries/) | SVG, page transitions (View Transitions first), Lottie, Rive, anime.js, Motion, React Spring, ASCII |
| [`web-3d`](web-3d/) | Zdog, Vanta.js, Vanilla-Tilt, Three.js, Spline |

### How they fit together

`web-design` runs the process and owns the rules. The other eight are deep references it points to (see the "Companion skills" table in `web-design/SKILL.md`). When two skills disagree, `web-design` wins, unless a companion lists an explicit, scoped override in its own `SKILL.md` ("Precedence" section). The user's brief beats all of them.

Start with `/web-design` in a project. On first run it sets up a `PRODUCT.md` describing the product and audience; every later command reads it.

## Install

Clone the repo, then make each skill folder visible to your agent. Linking (instead of copying) keeps them updatable with `git pull`.

```bash
git clone https://github.com/saadtahir-dev/web-design-skills.git
cd web-design-skills
```

**Claude Code** (user-wide; use `.claude/skills/` inside a project for project scope):

```bash
mkdir -p ~/.claude/skills
for s in web-*; do ln -s "$PWD/$s" ~/.claude/skills/$s; done
# helper agents used by web-design's live mode and image flow
mkdir -p ~/.claude/agents
cp web-design/agents/claude/*.md web-design/agents/cross-harness/impeccable-asset-producer.md ~/.claude/agents/
```

**Codex, Cursor and other harnesses that read `.agents/skills/`** (project scope):

```bash
mkdir -p .agents/skills
for s in /path/to/web-design-skills/web-*; do ln -s "$s" .agents/skills/$(basename "$s"); done
```

Codex discovers the helper agents in `web-design/agents/*.toml` automatically. For other locations, see your harness's skills documentation.

**Turn off overlapping skills.** If you have any of the source skills installed (listed below), disable them. Two sets of overlapping instructions bring back the conflicts this collection resolves.

### Requirements

- Node 18+ for `web-design/scripts/` and `web-motion-scroll/scripts/` (no npm dependencies)
- Python 3 for `web-design-references/scripts/design_audit.py`
- Optional: Playwright and ffmpeg for screenshot / contact-sheet helpers
- Optional, paid: `web-motion-scroll/scripts/kie.mjs` calls the kie.ai image/video API, and only runs with your own `KIE_AI_API_KEY`

## Credits

This collection is built on other people's work. Each skill's `NOTICE.md` lists copyright, license and what was changed; `licenses/` holds the upstream license files.

| Source | Author | License | Used in |
|---|---|---|---|
| [Impeccable](https://github.com/pbakaus/impeccable) | Paul Bakaus | Apache-2.0 | `web-design` (base) |
| [frontend-design](https://github.com/anthropics/claude-plugins-official), [theme-factory](https://github.com/anthropics/skills) | Anthropic | Apache-2.0 | `web-design`, `web-design-references` |
| [taste-skill](https://github.com/Leonxlnx/taste-skill) | Leonxlnx | MIT | `web-design`, `web-design-styles`, `web-design-mockups` |
| [awesome-design-md](https://github.com/VoltAgent/awesome-design-md) | VoltAgent | MIT | `web-design-references` |
| [skills](https://github.com/emilkowalski/skills) | Emil Kowalski | MIT | `web-motion-ui` |
| [web-animation-skills](https://github.com/iart-ai/web-animation-skills) | iart.ai | MIT | `web-design-styles`, `web-motion-ui`, `web-motion-scroll`, `web-motion-performance`, `web-motion-libraries` |
| [gsap-skills](https://github.com/greensock/gsap-skills) | GreenSock | MIT | `web-motion-scroll`, `web-motion-performance` |
| [scroll-craft](https://github.com/nateherkai/scroll-craft) | Nate Herk | MIT | `web-motion-scroll` |
| [claudedesignskills](https://github.com/freshtechbro/claudedesignskills) | Claude Skills Project | MIT | `web-design-references`, `web-motion-ui`, `web-motion-scroll`, `web-motion-libraries`, `web-3d` |

The DESIGN.md files in `web-design-references/library/design-md/` are third-party analyses of public websites. The brands they describe own their names, logos and trademarks; the files are for studying design principles, not for copying a brand's identity.

## License

MIT for the original work in this repository (see [LICENSE](LICENSE)). Adapted third-party material keeps its own license; see each skill's `NOTICE.md`.
