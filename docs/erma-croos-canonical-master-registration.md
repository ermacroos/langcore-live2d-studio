# Erma Croos — Canonical Master Registration

The source PSD composite is 5000 × 10000 px (1:2). To retain the full character without cropping, a 3:4 logical canvas of 7500 × 10000 px was created by adding 1250 transparent pixels to each horizontal side. The original artwork remains at its source resolution and position inside this padded canvas.

A separate 864 × 1152 Studio reference preview was downsampled from the padded logical canvas. It is a visual master reference only; do not use it as a replacement for native-resolution layer assets.

Coordinate transform from original PSD coordinates to the 864 × 1152 reference:

- scale = 1152 / 10000 = 0.1152
- x_studio = (x_psd + 1250) × 0.1152
- y_studio = y_psd × 0.1152

Every part bound and pivot must use this same transform. Preserve original PSD layer PNGs and native alpha for rig extraction.

Visual review: the full character remains visible from hat to boots. The source is a relaxed standing pose with arms close to the torso, not a wide A-pose; arm/sleeve separation and hidden underlayers remain mandatory QA items.

This milestone does not generate the 47-part decomposition and does not create rig.json or pack.json. No hidden pixels were painted or invented.
