# Erma Croos — Facial Geometry Measurement

## Scope

The facial PNG layers listed in `face_rig_map.json` were inspected by measuring non-transparent pixel bounds and mapping them to the original 5000 × 10000 PSD canvas. This is geometric inspection only; it does not create meshes, clipping masks, deformation, or tracking.

## Findings

- Both eyes have matching structural groups: sclera, iris/eye artwork, separate pupil, highlights, eye border, eyelid line/shadow, and lash components.
- The layers named `Parpado_I` and `Parpado_D` are thin curved line-art pieces, not a complete closed-eye drawing. Their presence alone does not prove a blink state exists.
- The separate pupil layers are candidates for independent gaze controls, but the current PNGs are not clipped by a runtime eye mask. A mask must be authored and tested before moving them.
- Eye outlines, sclera, and iris artwork overlap across several source layers. Preserve their original PSD offsets; do not center-crop individual parts or reset their origins.

## Rig readiness

| Feature | Evidence | Status |
|---|---|---|
| Eye gaze | Separate `Pupila_*`, `Sombra_Pupila_*`, iris/eye, and highlight layers | Candidate; requires sclera clipping mask and visual QA |
| Blink | `Parpado_*` line-art and `Sombra_Parpado_*` shadow only | Not validated; closed-eye artwork/shape key still needed |
| Brow motion | Separate `Ceja_I` and `Ceja_D` | Candidate; pivot and deformation need validation |
| Mouth | Seven mouth components | Candidate; no viseme set or mouth deformation tested |

## Safe implementation order

1. Preserve all source canvas offsets and build eye groups from the manifest.
2. Create a per-eye clipping mask from the visible sclera/eye aperture and verify that iris, pupil, and highlights remain inside it.
3. Add pupil translation only after checking the mask at center and edge positions; begin with a small range and tune from rendered previews.
4. Keep eyelid line art separate. Do not animate it as a full blink until a closed-eye pose is drawn or a tested deformation can close the aperture without gaps.
5. Implement eyebrow and mouth controls only after their pivots and deformation meshes are visually reviewed.

## Limitations

No Studio runtime rig, mesh, clipping mask, face tracking, blink animation, or expression parameters are produced by this measurement. The suggested control order is a preparation plan, not a completed rig.
