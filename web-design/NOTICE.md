# Notice

`web-design` is a merged skill. It combines and modifies the following works.
Files under `reference/` and `scripts/` that came from Impeccable keep their
content except for the changes listed in `MERGE-LOG.md`.

## Impeccable 3.5.0
Copyright 2025-2026 Paul Bakaus. Licensed under the Apache License 2.0
(`licenses/Impeccable-Apache-2.0.txt`). https://github.com/pbakaus/impeccable

Impeccable's own notice (reproduced):
- It builds on Anthropic's frontend-design skill (Apache 2.0, Copyright 2025 Anthropic, PBC).
- Its typography guidance incorporates additions from ehmo's typecraft-guide-skill
  (https://github.com/ehmo/typecraft-guide-skill; license per upstream repo).

Modified: copied `reference/` and `scripts/`; renamed `/impeccable` commands to
`/web-design`; rewrote script paths to `$SKILL_DIR`; removed `scripts/pin.mjs`
and `scripts/cleanup-deprecated.mjs`; disabled the upstream update check in
`scripts/context.mjs`; rewrote SKILL.md.

## frontend-design 1.1.1 (Anthropic)
Copyright 2025 Anthropic, PBC. Licensed under the Apache License 2.0
(`licenses/frontend-design-Apache-2.0.txt`).
https://github.com/anthropics/claude-plugins-official

Modified: its process, calibration list and writing guidance were merged into SKILL.md.

## taste-skill (design-taste-frontend, redesign-skill, soft-skill)
Copyright (c) 2026 Leonxlnx. Licensed under the MIT License
(`licenses/taste-skill-MIT.txt`). https://github.com/Leonxlnx/taste-skill

Modified: rewritten and merged into `reference/taste-rules.md`,
`reference/redesign.md`, `reference/premium-techniques.md` and
`reference/design-systems.md`, with conflicts resolved as described in `MERGE-LOG.md`.
