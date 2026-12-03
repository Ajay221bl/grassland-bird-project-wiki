---
title: "Variance-Covariance Matrix"
type: atomic
tags:
  - atomic
  - glms-and-mixed-models
aliases:
  - "vcov"
  - "V"
description: "A table of how uncertain each estimated effect is and how their uncertainties are related."
---

**In plain words:** This table holds the uncertainty of each effect and how those uncertainties move together. It is used to draw the confidence bands.

## In this project
The width of the confidence band at each point on the prediction curve is calculated from it (in R: `sqrt(rowSums((X %*% V) * X))`).

## Related
- **Read first:** [[Covariance]], [[Standard Error]]
- **Read next:** [[Prediction Curve and Confidence Band]]

---
*Map:* [[MOC - GLMs and Mixed Models]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
