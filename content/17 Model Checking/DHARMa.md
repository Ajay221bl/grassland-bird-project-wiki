---
title: "DHARMa"
type: atomic
tags:
  - atomic
  - model-checking
aliases:
  - "DHARMa package"
description: "An R package that checks models by comparing real data with data simulated from the model (Hartig 2026)."
---

**In plain words:** DHARMa is an R package that checks a model by simulating fake data from it and seeing whether the real data look like the fakes.

## What it means
It works for almost any model, including count models where ordinary residual plots are hard to read.

## In this project
You used `simulateResiduals(n = 250)` (250 fake data sets), `testDispersion()`, `testSpatialAutocorrelation()`, and saved its two-panel plot as a PNG.

## Related
- **Read first:** [[Simulation]]
- **Read next:** [[Scaled Residual]], [[QQ Plot]], [[Quantile Test]], [[DHARMa Functions]]

---
*Map:* [[MOC - Model Checking]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
