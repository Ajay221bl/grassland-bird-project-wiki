---
title: "Spatial Autocorrelation"
type: atomic
tags:
  - atomic
  - model-checking
aliases:
  - "Autocorrelation"
  - "Residual spatial autocorrelation"
description: "Nearby points being more alike than the model expects."
---

**In plain words:** Spatial autocorrelation means nearby points are more similar to each other than your predictors can explain.

## What it means
Nearby points share soil, landscape, management and even the same birds. If the predictors don't capture that, the leftovers of neighboring points will be similar. Then the points are partly repeating each other, which makes uncertainty ranges too narrow; in extreme cases it can even create false effects (Diniz-Filho et al. 2003).

## In this project
Weak but statistically clear: Moran's I of 0.050 and 0.042 (p < 0.001). It is mostly among nearby points within the same property.

## Related
- **Read first:** [[Tobler's First Law]], [[Independence]]
- **Read next:** [[Moran's I]], [[Why two diagnostic problems partly cancel]]

---
*Map:* [[MOC - Model Checking]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
