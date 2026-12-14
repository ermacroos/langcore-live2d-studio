# Erma Croos — Eye-Free Plate and Gaze Reconstruction QA

## Work performed

A provisional eye-free face plate was assembled from original exported PSD layers using the original 5000 × 10000 canvas offsets, with no resizing, painting, or inpainting. The plate includes head/face skin, ear artwork, facial shading, blush, nose, chin details, face line art, fringe shadow, and brows. Eye groups and mouth components were excluded.

A reconstruction script then placed the eye groups over this plate and generated a neutral state plus horizontal, vertical, and asymmetric gaze tests.

## QA result: rejected for rig use

The neutral reconstruction does not match the existing face assembly preview. The eye artwork appears incomplete and some eyelid/shadow components overlap incorrectly. The current composition order and eye sublayer grouping are not yet faithful to the source PSD. This is a useful diagnostic result, not an approved asset.

## What is learned

- A face-only base can be assembled from the exported PSD layers without destructive editing.
- The source layers' canvas coordinates are sufficient to place the components, but not sufficient to infer correct z-order.
- The existing eye assembly preview remains the visual reference; it should not be replaced by this reconstruction.
- Before gaze animation can be approved, the neutral reconstructed eyes must visually match the original face preview, including iris, highlights, eyelids, lashes, and shadows.

## Next work

1. Inspect the source PSD layer stack and merged composite to establish exact visibility and z-order.
2. Correct the per-eye assembly order and identify which components belong to the moving iris group.
3. Compare the reconstructed neutral state against the original preview at identical crop and scale.
4. Only after a neutral match, validate gaze offsets and clipping.

## Status

The eye-free plate is provisional. The gaze reconstruction is rejected by visual QA. No production rig, deformation mesh, blink, or face tracking has been implemented.
