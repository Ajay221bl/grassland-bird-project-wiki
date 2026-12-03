---
title: "Covariance"
type: atomic
tags:
  - atomic
  - habitat-measurement
aliases:
  - "Cov"
description: "A number that says whether two things go up and down together."
---

**In plain words:** Covariance tells you whether two things tend to rise and fall together (positive), move in opposite directions (negative), or have no pattern (near zero).

## What it means
Take pairs of values, like tree cover and grass cover in each pixel. For each pixel, ask: is tree above its average? Is grass above its average?
- If both are above (or both below), that pixel pushes covariance up.
- If one is above and the other below, it pushes covariance down.

Average over all pixels and you get the covariance. If one of the two never changes (for example, zero trees everywhere), covariance is zero.

For the curious, the formula is: Cov(T, G) = average of (Tᵢ − average T) × (Gᵢ − average G).

## In this project
Covariance between tree and grass cover, calculated among the pixels in each window, is [[Spatial Covariance]]. Because it multiplies percent by percent, the numbers are large (hundreds).

## Related
- **Read first:** [[Mean]], [[Variance]]
- **Read next:** [[Spatial Covariance]], [[Correlation]], [[Variance-Covariance Matrix]]

---
*Map:* [[MOC - Measuring Habitat]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
