# Erma Croos — Eye Gaze Prototype

## What was built

An offline prototype was generated from the original eye PNG layers. It exports each sclera alpha as a provisional aperture mask and composites the eye artwork at three horizontal offsets: -10 px, 0 px, and +10 px in the original 5000 × 10000 PSD coordinate system. Both eyes are shifted together for comparison.

## Visual QA

The three previews render and the eye artwork responds to translation. However, the circular eye/ring artwork approaches or overlaps the sclera boundary at the tested offsets. The current result is not a production-ready gaze rig. The sclera alpha is only a provisional clipping aperture; mask shape and layer ordering need refinement against the original PSD composite. Do not use ±10 px as a final tracking range.

## Required next work

1. Refine the aperture mask so the full iris/ring remains inside the visible eye opening.
2. Determine which sublayers move together and which highlights should remain fixed or follow the iris.
3. Test smaller offsets (initially ±2–4 px) after mask refinement.
4. Implement per-eye independent controls and validate asymmetrical gaze.
5. Only then expose runtime parameters such as `EyeBallX` and `EyeBallY`.

## Limitations

This is an offline image-compositing prototype. It does not modify the Live2D Studio runtime, create deformation meshes, add face tracking, or implement blink animation. No closed-eye artwork has been established by this step.
