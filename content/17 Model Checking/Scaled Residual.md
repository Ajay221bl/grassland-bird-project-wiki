---
title: "Scaled Residual"
type: atomic
tags:
  - atomic
  - model-checking
aliases:
  - "Scaled residuals"
  - "Quantile residual"
description: "Where a real value falls among the model's simulated values, from 0 to 1."
---

**In plain words:** A scaled residual says where the real value falls among its simulated values: 0 = below all of them, 0.5 = in the middle, 1 = above all of them.

## What it means
Simulate 250 data sets from the model. For each point, count what share of the simulated values are below the real one. If the model is right, the real value is just like one more simulation, so these shares should be spread evenly from 0 to 1 ([[Uniform Distribution|uniform]]).

![[fig_dharma_idea.png]]

Example: at BK1001, 138 of 250 simulated values were below the real count of 11 and 33 were tied, so its scaled residual is between 0.55 and 0.68.

## Related
- **Read first:** [[Simulation]], [[Residual]]
- **Read next:** [[Uniform Distribution]], [[QQ Plot]], [[KS Test]]

---
*Map:* [[MOC - Model Checking]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
