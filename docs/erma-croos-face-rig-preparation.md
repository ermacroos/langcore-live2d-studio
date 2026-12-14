# Erma Croos — facial rig preparation

The source PSD contains separate layers for both eyes, eyebrows, and mouth. The exact source names, PSD indices, filenames, and original canvas coordinates are recorded in the downloadable candidate package's `face_rig_map.json`.

- Left and right eye groups include eyelid, sclera, eye artwork, pupil, highlights, border, and lash components.
- Eyebrows: `Ceja_D`, `Ceja_I`.
- Mouth components include mouth cavity, tongue, teeth, lip lines, and lip shadow.

A diagnostic composite confirms the facial artwork can be assembled from the extracted layers. It is not a final texture or a validated z-order.

## Proposed parameter plan (implementation pending)

| Parameter | Range | Driver |
|---|---:|---|
| EyeOpenL / EyeOpenR | 0–1 | blink |
| EyeBallX / EyeBallY | -1–1 | gaze |
| BrowLY / BrowRY | -1–1 | expression |
| MouthOpenY | 0–1 | voice / expression |
| MouthForm | -1–1 | vowel / smile |

## Remaining work

1. Verify exact z-order against the full PSD composite.
2. Build blink masks/meshes that close naturally without gaps.
3. Define pupil clipping inside each eye boundary.
4. Prepare mouth shapes/phonemes; current PSD mouth parts alone do not prove a complete phoneme set.
5. Validate pivots and deformation meshes in the target runtime.

Face tracking, meshes, physics, and a runtime rig are not yet implemented.
