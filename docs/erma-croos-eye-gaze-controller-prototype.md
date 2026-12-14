# Erma Croos — Eye Gaze Controller Prototype

## Deliverable

A small framework-independent JavaScript controller was created in a separate prototype package. It accepts normalized `x/y` values and returns `EyeBallX` and `EyeBallY` offsets in provisional PSD pixels.

## Behavior

- Clamp normalized inputs to [-1, 1].
- Apply a 0.02 dead zone.
- Map to provisional ±2 PSD pixels.
- Apply exponential smoothing with an 80 ms default time constant.
- Provide reset() for neutral reinitialization.

## Validation

The Node.js test script passed 8 assertions covering neutral state, positive/negative extremes, clamping, dead zone, invalid numeric input, reset, and smoothing.

## Scope and limitations

This is a pure parameter controller. It does not render or move the PNG layers, and it is not wired into LangCore or a Live2D runtime. The ±2 px range remains provisional. Sclera masks, Photoshop blend/clipping parity, blink, mesh deformation, face tracking, and per-eye convergence remain unimplemented.

The package contains `eye_gaze_controller.js`, `test_eye_gaze_controller.mjs`, `eye_gaze_parameter_spec.json`, and a README.
