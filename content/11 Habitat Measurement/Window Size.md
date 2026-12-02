---
title: "Window Size"
type: atomic
tags:
  - atomic
  - habitat-measurement
aliases:
  - "Moving window"
  - "Windows"
  - "0.81 ha"
  - "7.29 ha"
  - "65.61 ha"
description: "The square block of pixels around a point over which spatial covariance is computed."
---

**In one line:** The window is how far around the point you look.

## From first principles
To describe a point's surroundings you must choose a neighborhood. Small windows see only what is next to the point. Large windows see the landscape. Neither is correct in general. The right window is the one that matches how the bird uses space.

| Window | Side | Area | Column |
|:--:|:--:|:--:|:--|
| 3 × 3 | 90 m | 0.81 ha | `SpCov3` |
| 9 × 9 | 270 m | 7.29 ha | `SpCov9` |
| 27 × 27 | 810 m | 65.61 ha | `SpCov27` |

The largest window reaches about 405 m from the point, close to the 400 m outer [[Distance Band]].

## Connections
- **Builds on:** [[Pixel]], [[Hectare]]
- **Leads to:** [[Spatial Scale]], [[Spatial Covariance]], [[Models M2a to M2c]]

---
*Map:* [[MOC - Measuring Habitat]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
