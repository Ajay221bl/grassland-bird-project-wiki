---
title: "Flood Masking"
type: atomic
tags:
  - atomic
  - habitat-measurement
aliases:
  - "JUNMASK"
  - "Masked pixels"
description: "Blanking out flooded areas in satellite images, which leaves missing values."
---

**In plain words:** Flooded ground was blanked out of the satellite maps, so some points have no value.

## What it means
Water confuses the satellite plant estimates; a flooded field looks nothing like a dry one from space. So mapmakers "mask" (blank out) flooded pixels. A blanked pixel has no cover value, so a window that includes it has no covariance value.

## In this project
Spatial covariance is missing at 39 points for this reason (the habitat file name includes "JUNMASK", June mask). Those points were dropped. See [[Complete-Case Analysis]].

## Related
- **Read first:** [[Remote Sensing]], [[Pixel]]
- **Read next:** [[Missing Value (NA)]], [[Complete-Case Analysis]]

---
*Map:* [[MOC - Measuring Habitat]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
