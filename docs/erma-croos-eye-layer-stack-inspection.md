# Erma Croos — Eye Layer Stack Inspection

## New visual inspection assets

A reproducible layer-stack inspection was generated from the exported PNGs and the manifest. All layers are placed on the original 5000 × 10000 PSD canvas coordinate system, then viewed through a common face crop. The contact sheet separates the face-base group, full left/right eye groups, inner eye-core subsets, and brows.

## Confirmed source grouping

- Left eye group: PSD indices 94–118.
- Right eye group: PSD indices 119–143.
- Brows: PSD indices 144–145.
- Face/ear base inspected: PSD indices 72–86.

The full eye groups render as coherent isolated eye assemblies when their source layers are composited in ascending index order. The smaller inner-core subsets still include broad purple shadow regions, showing that the moving iris cannot safely be inferred by selecting only the layers named “Ojo”, “Anillos”, and “Pupila”. Additional separation and mask tests are required.

## Key implication for gaze rigging

Keep the full eye group static while identifying the actual movable iris/pupil subassembly. The likely moving candidates include the eye artwork/rings/pupil and selected highlights, but their exact membership must be established by differential renders against the merged reference. Do not move the entire eye group: that would move eyelids, lashes, and shadows.

## Deliverables

- `eye_layer_stack_contact_sheet.jpg`: side-by-side visual inspection of face base, full eyes, core subsets, and brows.
- `eye_layer_stack_audit.json`: original indices, source names, offsets, dimensions, group membership, and limitations.
- `build_eye_layer_stack_audit.py`: reproducible generator.
- Individual `*_stack.png` composites for each inspected group.

## Limitations

The source PNG exports preserve alpha and offsets, but not necessarily Photoshop blend modes, clipping masks, group opacity, or visibility semantics. The previews are inspection aids, not final rig assets. No gaze animation, blink pose, mesh, or runtime parameter has been implemented.
