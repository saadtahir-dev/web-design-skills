# scripts

From iart-ai/web-animation-skills (MIT). Only a header comment in `seek-shot.sh` was changed. Used by `reference/glass.md`
to verify standalone demos.

| Script | What it does | Needs |
|---|---|---|
| `seek-shot.sh <file.html> [t ...]` | Opens the page with `?t=N` (the demo's freeze harness) and screenshots each moment to `frame-<t>.png` in the current folder. Defaults to 0, 1.5, 3. | `npx`; Playwright Chromium (`npx playwright install chromium` once). `npx -y` may download Playwright on first run. |
| `contact-sheet.sh <out.png> <frame.png ...>` | Tiles frames side by side into one image. All frames must share a height. | `ffmpeg` |

Run them from the folder where the demo lives. Not copied: `probe-mp4.sh` (video
rendering checks, not used by any style here).
