# Erma Croos — Eye Gaze Reconstruction Prototype

## What was assembled
A cropped facial reconstruction was generated from the exported PSD layers, preserving their original 5000 × 10000 canvas offsets. The static eye components remain fixed while candidate iris/pupil layers move independently. Their alpha is clipped by the corresponding sclera alpha as a provisional aperture.

## Test states
The sheet contains neutral, horizontal ±2 px, vertical ±2 px, independent left/right +2 px, and opposed ±2 px states. Individual PNGs are also included.

## Visual QA
The neutral reconstruction is coherent enough to inspect controlled offsets. The movement is subtle at full-face scale. The fixed sclera alpha is only a provisional mask and may be too restrictive for final movement. The result is not approved as a production rig asset.

## Candidate groups
- Left moving group: PSD indices 100–109; provisional mask index 98.
- Right moving group: PSD indices 125–134; provisional mask index 123.
- Static eye parts remain in their original positions.

## Limitations
The PNG export does not retain Photoshop blend modes, clipping groups, layer opacity, or all visibility semantics. This prototype is an offline composite only. No Live2D runtime rig, deformation mesh, blink animation, or face tracking is implemented.
