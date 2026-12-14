# Erma Croos — Eye Gaze Calibration Sweep

## Generated calibration states

A 17-state offline sweep was rendered from the exported PSD layers on the original canvas coordinate system:

- Neutral.
- Horizontal offsets: -3, -2, -1, +1, +2, +3 px.
- Vertical offsets: -3, -2, -1, +1, +2, +3 px.
- Four diagonal offsets at ±2 px.

Both eyes are translated together in this sweep. The candidate moving groups remain PSD indices 100–109 (left) and 125–134 (right), clipped provisionally by sclera alpha layers 98 and 123.

## Parameter proposal

The accompanying JSON proposes normalized `EyeBallX` and `EyeBallY` controls in [-1, 1], mapped provisionally to ±2 PSD pixels, with 0 as neutral. This is a design specification for later runtime integration, not an implemented control.

## QA and limitations

The sweep provides a denser visual comparison than the previous eight-state sheet. It does not prove natural gaze, exact Photoshop parity, or a production-safe movement range. The sclera alpha remains provisional; the exported PNGs do not preserve all PSD blend modes and clipping relationships. The ±2 px mapping is a conservative prototype proposal only and must be validated in the actual renderer at full-face scale.

No runtime rig, mesh deformation, blink, or face tracking has been implemented.
