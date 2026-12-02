---
title: "Model Assumptions"
type: atomic
tags:
  - atomic
  - model-checking
aliases:
  - "Assumptions"
description: "The conditions under which a model's estimates and intervals are trustworthy."
---

**In one line:** Every model makes promises about the data. Check them.

## The six for this project's Poisson GLMMs
1. Variance equals mean given predictors.
2. Straight-line effects on the log scale.
3. Points independent after accounting for property, including in space.
4. Property intercepts normally distributed (can't check with five).
5. No single point drives results.
6. Fit converged and not singular.

## Connections
- **Builds on:** [[Model Diagnostics]]
- **Leads to:** [[Underdispersion]], [[Nonlinearity]], [[Spatial Autocorrelation]], [[Outlier Test]]

---
*Map:* [[MOC - Model Checking]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
