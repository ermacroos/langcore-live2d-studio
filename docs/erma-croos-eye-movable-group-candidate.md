# Erma Croos — Eye Movable Group Candidate

This classification is based on visual inspection of the isolated source-layer atlas. It is a candidate grouping, not a rig implementation.

## Left eye

- Static lid/lashes/under-eye: PSD 94–97, 111–118
- Static sclera/shadow: PSD 98–99
- Candidate moving iris/pupil assembly: PSD 100–109
- Static eye border: PSD 110

## Right eye

- Static lid/lashes/under-eye: PSD 119–122, 136–143
- Static sclera/shadow: PSD 123–124
- Candidate moving iris/pupil assembly: PSD 125–134
- Static eye border: PSD 135

## Visual interpretation

The isolated layer atlas shows that `Ojo_*` is the green iris/base artwork. `Sombra1_Ojo_*`, `Sombra2_Ojo_*`, `Anillos_Ojo_*`, `Brillo_Ojo_*`, `Sombra_Pupila_*`, `Pupila_*`, and the separate highlight layers form a coherent iris/pupil candidate group. Eyelids, lashes, under-eye shading, sclera, and eye border should remain static in the first gaze test.

## Required validation before rigging

1. Reconstruct the neutral eye from all layers and compare it with the merged PSD reference.
2. Move only the candidate group by small offsets while clipping it to the sclera aperture.
3. Check that highlights remain visually attached and no empty gaps appear.
4. Validate each eye independently and then together at full-face scale.

The classification does not prove final Photoshop blend/clipping behavior. No mesh, tracking, blink, or production rig is included.
