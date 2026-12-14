# Erma Croos — facial component inspection atlas

The inspection atlas is generated from the 43 source entries currently grouped in face_rig_map.json:
- 17 left-eye components
- 17 right-eye components
- 2 eyebrow components
- 7 mouth components

The atlas is a layer-by-layer inspection aid, not a final rendered facial texture. Each thumbnail is shown independently to make component boundaries and source content easier to inspect.

## Rigging validation gates
- Confirm the intended PSD visibility/z-order against the merged PSD composite.
- Confirm eyelid artwork supports a closed-eye state before implementing blink interpolation.
- Clip iris/pupil movement to the sclera/eye aperture.
- Keep highlights attached to the intended eye/pupil movement.
- Confirm mouth component visibility states before defining phoneme parameters.

Do not infer a complete blink or phoneme set solely from the existence of separate layers. Runtime deformation and face tracking remain unimplemented.
