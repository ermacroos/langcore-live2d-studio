# Erma Croos — Facial PSD Stack Order Audit

## Source and method

The original PSD has 170 exported content layers, indexed 2–171. This audit isolates facial layers 72–145 and records their original PSD indices, names, offsets, and dimensions. A comparison was made by alpha-compositing these layers in ascending and descending index order over the same 1050 × 670 px facial crop.

## Finding

Ascending index order (72 → 145) visibly reconstructs the face features: ears, head, shading, mouth, both eye assemblies, lashes, and brows. Descending order places the face details behind the base and fails to show the facial features. Therefore ascending order is the useful starting order for a layer-based reconstruction.

This is not proof that a plain PNG alpha composite exactly reproduces Photoshop's merged result. The ascending reconstruction still differs from the PSD merged composite, likely because the export does not preserve all Photoshop layer compositing behavior, visibility state, blend modes, or clipping relationships. Do not call it pixel-identical or production-ready.

## Eye subgroups in source index order

- Left eye: 94–118. The order includes under-eye details, eyelid/shadow, sclera, eye artwork, rings, pupil/shadow, highlights, border, and lashes.
- Right eye: 119–143, with corresponding components.
- Brows: 144–145.

Keep the source indices and original x/y offsets. Do not reorder sublayers by visual guess or treat the whole eye as a single movable PNG. For a gaze rig, first isolate the moving pupil/iris group, preserve static eyelid/lash artwork, and create a verified clipping aperture.

## Next validation

1. Compare each eye subgroup independently against the PSD merged reference.
2. Determine exact clipping and blend behavior for sclera, eye art, and highlights.
3. Establish a neutral reconstruction that visually matches the merged PSD before approving any gaze motion.
4. Use the PSD application or an exporter that preserves layer blend modes and clipping masks if exact parity is required.

## Status

This audit identifies a useful source-index order, not a finished neutral reconstruction, rig, blink, or face-tracking implementation.
