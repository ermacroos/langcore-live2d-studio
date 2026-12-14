# Erma Croos — Full-Face Gaze Integration Review

## Review outcome

A full-face comparison was assembled from the existing face preview and the eye-layer gaze composites. Visual inspection showed that simply overlaying the moved iris layers on top of the already-composited face duplicates eye highlights/iris details. The face preview is therefore useful as a placement reference, but the overlay sheet is **not** an approved integration asset and must not be used as a final rig preview.

## What this establishes

- The eye group coordinates align with the face preview's 5000 × 10000 PSD coordinate system.
- The ±2 px tests are subtle at full-face scale.
- Independent left/right offsets can be generated, but a natural gaze cannot be judged reliably while the original eye pixels remain underneath the moved layers.
- The current exported layer set does not include a clean face-only plate with the eye contents removed. A proper integration needs either the original PSD with visibility toggles, a reconstructed clean plate, or a carefully painted inpaint/cleanup layer.

## Next required operation

1. Reopen the original PSD and export a face base with the eye contents hidden while preserving skin, eye socket shadows, brows, lashes, and facial line art.
2. Rebuild each eye from the ordered source layers on that clean plate.
3. Add sclera clipping and render neutral, horizontal, vertical, and asymmetric states.
4. Compare the rebuilt neutral state pixel-for-pixel against the original merged PSD before approving any motion range.

## Status

No runtime rig, mesh deformation, tracking, or blink animation has been implemented. The overlay attempt is recorded as a rejected visual QA iteration rather than a completed integration.
