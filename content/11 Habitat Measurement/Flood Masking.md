---
title: "Flood Masking"
type: atomic
tags:
  - atomic
  - habitat-measurement
aliases:
  - "JUNMASK"
  - "Masked pixels"
description: "Removing flooded pixels from satellite imagery, leaving missing values."
---

**In one line:** Flooded ground was blanked out of the maps.

## From first principles
Water confuses vegetation estimates. A flooded field looks nothing like a dry one from space. So analysts mask, or blank out, flooded pixels. Masked pixels give no cover value, so any window that depends on them gives no covariance.

## In this project
Spatial covariance is missing at 39 points for this reason (the habitat file name includes "JUNMASK"). Those points were dropped. See [[Complete-Case Analysis]].

## Connections
- **Builds on:** [[Remote Sensing]], [[Pixel]]
- **Leads to:** [[Missing Value (NA)]], [[Complete-Case Analysis]]

---
*Map:* [[MOC - Measuring Habitat]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
