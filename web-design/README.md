# web-design

Core skill: design process, direction and quality rules for websites and app UI, with 23 commands (`/web-design craft`, `critique`, `audit`, `polish`, `typeset`, `animate`...).

## Files

- `SKILL.md`: setup, design process, rules, commands, routing
- `reference/`: one file per command, plus `taste-rules.md`, `redesign.md`, `premium-techniques.md`, `design-systems.md`
- `scripts/`: Node helpers (context, palette, anti-pattern detector, critique storage, live mode). Node 18+, no npm dependencies
- `agents/`: two helper subagents (Codex `*.toml` + `openai.yaml`; Claude Code `claude/`; generic `cross-harness/`)
- `MERGE-LOG.md`: how the sources were combined, every conflict and how it was resolved, what was dropped
- `NOTICE.md`, `licenses/`: credits and upstream licenses

## Helper agents

`reference/codex.md` and `reference/live.md` call two helper subagents by name. Keep the names unchanged.

- **Codex:** discovered automatically from `agents/*.toml` inside the installed skill.
- **Claude Code:** copy them into your agents folder:

      cp agents/claude/impeccable-manual-edit-applier.md ~/.claude/agents/
      cp agents/cross-harness/impeccable-asset-producer.md ~/.claude/agents/

- **Other harnesses:** see `agents/cross-harness/`.

## Install

See the [repository README](../README.md#install). If you also have the original source skills installed, turn them off: two sets of overlapping instructions bring back the conflicts this skill resolves.

## Built from

- Impeccable 3.5.0 (pbakaus/impeccable)
- design-taste-frontend, redesign-existing-projects, high-end-visual-design (Leonxlnx/taste-skill)
- frontend-design (Anthropic)

See `NOTICE.md` for copyright and license details.
