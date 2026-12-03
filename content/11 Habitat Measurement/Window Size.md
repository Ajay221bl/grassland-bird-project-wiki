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
description: "The square of pixels around a point used to calculate spatial covariance."
---

**In plain words:** The window is how big a square around the point you look at.

## What it means
To describe the surroundings of a point, you have to decide how far around it to look. A small window sees only what is right next to the point. A large window sees the wider landscape. Neither is "right" in general; the best one matches how far the birds respond to habitat.

| Window | Side | Area | Column |
|:--:|:--:|:--:|:--|
| 3 × 3 pixels | 90 m | 0.81 ha | `SpCov3` |
| 9 × 9 pixels | 270 m | 7.29 ha | `SpCov9` |
| 27 × 27 pixels | 810 m | 65.61 ha | `SpCov27` |

The largest window reaches about 405 m from the point, close to the 400 m outer limit of bird counting ([[Distance Band]]).

## Related
- **Read first:** [[Pixel]], [[Hectare]]
- **Read next:** [[Spatial Scale]], [[Spatial Covariance]], [[Models M2a to M2c]]

---
*Map:* [[MOC - Measuring Habitat]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
