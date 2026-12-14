# Erma Croos — Native Renderer Eye-Gaze Integration Plan

## Repository integration discovery

The Studio already has a character-agnostic eye-gaze path. Do not add a second controller to `src/engine` and do not hardcode Erma's ID there.

- `ParamEyeBallX` / `ParamEyeBallY`: binocular base gaze, each in [-1, 1].
- `ParamEyeBallDiffX` / `ParamEyeBallDiffY`: per-eye differential controls.
- `resolveSideEyeGaze` combines base and differential values and clamps each eye to [-1, 1].
- `render.eyeGaze` in the character's `pack.json` overrides engine defaults.
- The WebGL2 renderer applies separate travel to iris, pupil, and main/sub highlights, with eye-size scaling derived from the sclera bounds.
- Iris/pupil parts are clipped using `clipBy` to the matching sclera part.

Relevant implementation:
- `src/engine/eyeGazeConfig.ts`
- `src/engine/partRole.ts`
- `src/engine/webglRenderer.ts`
- `src/characters/types.ts`
- `tests/eyeGazeConfig.test.mjs`

## Erma PSD geometry observed

Original PSD canvas: 5000 × 10000 px.

The sclera PNGs are each 202 × 116 px:
- Left sclera (character left): PSD layer 98, offset (2621, 1174).
- Right sclera (character right): PSD layer 123, offset (2153, 1174).

Candidate moving layer families:
- Character-left iris assembly: PSD 100–104, plus pupil/shadow 105–106 and highlight details 107–109.
- Character-right iris assembly: PSD 125–129, plus pupil/shadow 130–131 and highlight details 132–134.

Static candidates include sclera/shadow, eyelids, lashes and eye border. These source families still need faithful compositing and native-alpha verification before they can become pack parts.

## Proposed part mapping

When building the schema-2 rig, use character-relative side naming and the engine's canonical role IDs:

| Source content | Candidate part ID | Renderer behavior |
|---|---|---|
| Esclera_I | `eye_L_sclera` | stencil aperture |
| Ojo_I + iris shadows/rings | `eye_L_iris` | iris travel, clipped by left sclera |
| Pupila_I + pupil shadow | `eye_L_pupil` | pupil travel, clipped by left sclera |
| Main eye glints | `eye_L_highlight_main` | main highlight travel |
| Secondary glints | `eye_L_highlight_sub` | sub-highlight travel |
| Esclera_D | `eye_R_sclera` | stencil aperture |
| Ojo_D + iris shadows/rings | `eye_R_iris` | iris travel, clipped by right sclera |
| Pupila_D + pupil shadow | `eye_R_pupil` | pupil travel, clipped by right sclera |
| Main eye glints | `eye_R_highlight_main` | main highlight travel |
| Secondary glints | `eye_R_highlight_sub` | sub-highlight travel |

Do not use the above mapping as final export instructions until each combined layer has been visually compared against the merged PSD. The exact allocation of the small glints between main and sub-highlight still needs inspection.

## Conservative calibration proposal

The original sclera width is 202 px and height is 116 px. Previous offline tests used ±2 PSD px as a cautious visual probe. The Studio renderer's config values are travel multipliers in the renderer's own canvas coordinate space and are then scaled by sclera dimensions; they are not direct PSD-pixel offsets. Therefore, do not copy the earlier standalone controller's `maxOffsetPx: 2` into `render.eyeGaze`.

Start with the engine's existing layered defaults only after the schema-2 pack canvas and eye bounds are established. Then tune `irisX`, `irisUpY`, `irisDownY`, `pupilX`, `pupilUpY`, `pupilDownY`, `highlightMainX/Y`, and `highlightSubX/Y` against the real renderer.

## Important correction

The standalone JavaScript controller produced in the previous offline step is not the integration target for this repository. It is an isolated input-shaping experiment and is not connected to LangCore. The native renderer already owns gaze smoothing/geometry and per-eye differential handling. Use the existing native parameters and per-pack config instead of maintaining a duplicate controller.

## Blocking requirements before implementation

1. Finish the canonical 3:4 master / source-canvas registration workflow.
2. Extract actual role-specific, native-alpha PNG parts; do not treat the 170 PSD layer exports or the 47-part functional map as a completed 47-part rig.
3. Create a schema-2 `rig.json` with correct full-canvas dimensions, bounds, pivots, z-order, and sclera `clipBy` references.
4. Create the schema-1 `pack.json` with Erma's approved creator/credit/license terms.
5. Run `npm run check:packs`, `npm run build`, and the existing eye gaze tests, then visually QA desktop and mobile.

No character pack assets or runtime integration are created by this plan. It records the correct integration surface and the remaining blockers.
