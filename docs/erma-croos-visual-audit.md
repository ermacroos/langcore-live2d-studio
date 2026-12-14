# Erma Croos — visual layer audit

Source inspected: 5000 × 10000 px PSD, 90 exported RGBA layers.

## Findings
- Isolated layers cover hat, ribbons, rear hair, jacket, sleeves, arms, hands, torso, trousers, legs, shoes, ears, and facial/mouth elements.
- No independently named eye, iris, pupil, eyelid, or eyebrow layers are present in the 90-layer export.
- The head base appears without visible eyes in the layer contact sheet.
- Mouth elements exist as separate layers, but their composite order and suitability for animation still require validation.

## Rigging blockers
- Arm/forearm/hand separation exists, but shoulder and elbow overlap extensions have not been validated.
- Leg and trouser pieces need hip/knee overlap review.
- Hair, hat, jacket, and lapels require z-order validation.
- Shadows should remain independent from base geometry.

The 47-part map is a functional grouping, not a claim that 47 deformation-ready meshes exist. No numeric pivots or FFD meshes are approved yet.
