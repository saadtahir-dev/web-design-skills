# Merge log: web-3d (`web-3d`)

How this skill was built. Status: **released 2026-12-03.**

## Sources

| Rank | Source | Location | Size (approx lines) | License |
|---|---|---|---|---|
| 1 | lightweight-3d-effects | `lightweight-3d-effects` | SKILL 1091 + refs ~3484 (+ assets) | MIT (claudedesignskills) |
| 2 | threejs-webgl | `threejs-webgl` | SKILL 581 + refs ~1296 (+ starter) | MIT (claudedesignskills) |
| 3 | spline-interactive | `spline-interactive` | SKILL 756 + api 530 | MIT (claudedesignskills) |

Not merged / not recreated: react-three-fiber, babylonjs, playcanvas, aframe-webxr, pixijs-2d, blender, substance (out of scope for this collection).

## Structure decision

Split by job:

| File | Role |
|---|---|
| `choose.md` | When to use which tool; deleted-stack ban |
| `lightweight.md` | Zdog + Vanta + Vanilla-Tilt |
| `threejs.md` | Scene setup and patterns |
| `materials.md` | Material decision tree |
| `optimize.md` | Checklist expanding `performance.md` §9 |
| `spline.md` | Editor → React/web embed |

Huge API/example dumps (zdog_api, vantajs_effects, tilt_patterns, asset READMEs) condensed into working patterns; upstream docs remain authoritative for exhaustive shape lists.

## Where each source went

| Source | Destination |
|---|---|
| lightweight-3d-effects SKILL (Zdog/Vanta/Tilt + perf/pitfalls) | `reference/lightweight.md`, parts of `optimize.md` / `choose.md` |
| threejs-webgl SKILL | `reference/threejs.md` |
| threejs materials_guide | `reference/materials.md` |
| threejs optimization_checklist | `reference/optimize.md` |
| threejs api_reference | Condensed into `threejs.md` / `materials.md` |
| spline-interactive SKILL + api_reference | `reference/spline.md` |
| performance.md §9 (library, not a source skill) | Pointed from SKILL + `optimize.md` (not duplicated verbatim) |

## Conflicts and resolutions

| # | Conflict | Sources | Resolution | Why |
|---|---|---|---|---|
| T1 | R3F as default React path | threejs, spline related links | Vanilla Three or Spline React only; R3F out of scope | Brief: stacks out of scope for this collection |
| T2 | Babylon / PlayCanvas / A-Frame as alternatives | spline related | Dropped | Deleted on purpose |
| T3 | Vanta multi-effects / always-on | lightweight | One instance; IO lazy; mobile/RM static | Perf + `web-design` |
| T4 | Tilt `scale: 1.1` | Vanilla-Tilt examples | Cap ≤ 1.05; fine-pointer + RM | `web-motion-ui` / web-design |
| T5 | Full `devicePixelRatio` | threejs starter | `Math.min(dpr, 2)` | Perf checklist |
| T6 | Purple gradient mobile fallback example | lightweight | Allowed only as placeholder code smell; prefer brand tokens | `web-design` AI tells |
| T7 | Perf ownership | threejs checklist vs library §9 | Library §9 remains summary; this skill expands | Brief |
| T8 | Emoji service cards in combined demo | lightweight Pattern 4 | Not endorsed as a design pattern | `web-design` |

## Additions **[added]**

- Explicit deleted-stack ban in SKILL / choose / spline.
- Pointer to `performance.md` §9 as the canonical summary.
- Tilt / Vanta reduced-motion and hover gating aligned with `web-motion-ui`/8.

## Dropped content

| Content | From | Why |
|---|---|---|
| Full zdog/vanta/tilt API encyclopedias | references/* | Condensed |
| Python setup generators / texture scripts | threejs, lightweight, spline scripts | Optional boilerplate; not required |
| starter_scene / starter_lightweight asset trees | assets/ | Large demos; not shipped in merge |
| R3F / babylon / playcanvas / aframe / pixi guidance | related skills sections | Deleted |
| Persona fluff | — | Not instruction |

## Verification

- License: MIT copy from sibling `web-motion-ui/licenses/claudedesignskills-MIT.txt`.
- SKILL.md front matter checked (no `: ` in description values; ~398 chars).
- Sources: all three SKILL.md files read in full; threejs optimization_checklist + materials_guide + api_reference read; spline api_reference read in full; lightweight SKILL read in full; zdog/vanta/tilt encyclopedias (~3.4k lines) structure + opening sections read and condensed (not every shape prop table copied).
- Not run: WebGL demos, Spline network load, Draco pipeline, Lighthouse on a 3D page.

## Open points for review

1. Confirm no R3F escape hatch even for internal experiments.
2. Whether to ship a minimal `scripts/` Three boilerplate (sources had `setup_scene.py`); currently omitted.
3. After install, add a one-line hook in `performance.md` §9 from "Details: `web-3d`" → `web-3d`.
4. Spline vanilla (non-React) snippet depth: expand if Astro embeds are common.
5. Condensation of ~3.4k-line lightweight refs: expand Zdog shape catalog if agents miss APIs.

## Resolved open points (2026-12-03)

1. No React Three Fiber escape hatch; the stacks are out of scope for this collection.
2. No Three.js boilerplate script; generator scripts were dropped in earlier categories for the same reason.
3. `web-design-references` `performance.md` Section 9: now names `web-3d` (done at install).
4-5. Expand Spline vanilla snippets or the Zdog catalog only if agents miss APIs in practice.
