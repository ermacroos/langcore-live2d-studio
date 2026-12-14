# Erma Croos — Eye Rig Candidate Export and Mask QA

## Scope

This is an offline preparation milestone. It does not create a production rig, blink animation, face-tracking integration, or approved character pack.

## Source measurements

- Source PSD canvas: 5000 × 10000 px.
- Character-left sclera source: PSD layer 98, origin (2621, 1174), 202 × 116 px.
- Character-right sclera source: PSD layer 123, origin (2153, 1174), 202 × 116 px.
- Original pixel coordinates are retained in `eye_rig_candidate_manifest.json`.

## Candidate eye groups exported

For each eye, the candidate export separates:
1. sclera aperture,
2. iris artwork and rings,
3. pupil and pupil shadow,
4. highlights,
5. static eyelid / lash / under-eye artwork.

The grouping is intentionally provisional. It is based on the isolated PSD layer artwork and names, not a complete reconstruction of Photoshop blend modes, clipping groups, or layer visibility.

## Mask and movement check

The offline script `test_eye_rig_candidate_motion.py` exercises nine positions (neutral, four cardinal directions, four diagonals) for both eyes. It reapplies the sclera alpha mask after moving the iris/pupil/highlight components.

Result: **PASS — zero non-transparent moving pixels outside pixels where the sclera mask alpha is exactly zero**, across all 18 side/position combinations.

This is only a mask-leakage unit check. It does not establish that the moved eye looks correct at production scale, nor that the alpha stack matches the PSD merged composite. The ±2 px positions are conservative visual probes in original PSD coordinates, not approved tracking ranges or direct `render.eyeGaze` values.

## Candidate outputs

- `eye_L_*_candidate.png` and `eye_R_*_candidate.png`: separate RGBA component candidates.
- `eye_L_neutral_candidate.png` and `eye_R_neutral_candidate.png`: provisional neutral eye stacks.
- `eye_rig_candidate_contact_sheet.jpg`: both neutral eye previews.
- `eye_gaze_independent_component_sweep.jpg`: nine-position movement preview for the character-left eye.
- `eye_gaze_mask_leak_test.json`: machine-readable mask test result.
- `eye_rig_candidate_manifest.json`: source indices, coordinate bounds, alpha pixel counts, and caveats.
- `build_eye_rig_candidates.py` and `test_eye_rig_candidate_motion.py`: reproducible offline scripts.

## Remaining blockers

1. Compare the neutral eye stacks pixel-aligned against the merged PSD face crop; the current layer compositor does not preserve PSD blend modes, clipping groups, or visibility state.
2. Verify that the candidate pupil/highlight grouping matches the artist's intended layer semantics.
3. Establish the face base and eye occlusion order, including the hair strands crossing the eyes.
4. Split static lids/lashes further only if the rig requires eyelid deformation.
5. Convert the verified components to the Studio's canonical 864 × 1152 master coordinate space, then define bounds, pivots, mesh density, z-order, and `clipBy`.
6. Validate blink only if the PSD supplies a genuine closed-eye state; no blink state is claimed here.

## Integration note

The repository's native renderer already supports independent sclera, iris, pupil, and highlight roles. Erma's pack should use those existing roles and the per-pack `render.eyeGaze` configuration after the candidate art is verified. Do not add a second global eye controller.
