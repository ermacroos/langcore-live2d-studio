# Erma Croos — Eye Gaze Refinement Tests

## Generated tests

The refinement sheet contains nine rendered states using the original PSD layer coordinates:

- centered baseline;
- both eyes shifted horizontally by ±2 px and ±4 px;
- left eye only and right eye only shifted by +2 px;
- both eyes shifted vertically by ±2 px.

Two additional PNGs preserve the asymmetric +2 px cases separately. All outputs are offline composites, not runtime rig assets.

## Visual assessment

- Small offsets produce a visibly smaller change than the earlier ±10 px prototype.
- Independent eye movement is technically possible in the compositor, but the current pair does not yet read as a fully natural convergent gaze. The eyes must be calibrated together in a full-face preview.
- The circular iris/ring artwork still has a layered, partially clipped appearance at the sclera boundary. The current sclera alpha is a provisional clipping mask, not a final artist-approved eye aperture.
- Vertical ±2 px tests are generated, but they are not approved as a tracking range.

## Current recommendation

Use the center position as the only safe default. Keep ±2 px as a test range for subsequent full-face evaluation; do not expose ±4 px or vertical movement to users yet. Refine the eye aperture and confirm which eye sublayers should move as a single group before building runtime parameters.

## Not implemented

No Live2D runtime integration, mesh deformation, face tracking, blink animation, or expression controls were added. This step only produces inspection composites and the script that reproduces them.
