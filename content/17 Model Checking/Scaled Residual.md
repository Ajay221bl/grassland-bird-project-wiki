---
title: "Scaled Residual"
type: atomic
tags:
  - atomic
  - model-checking
aliases:
  - "Scaled residuals"
  - "Quantile residual"
description: "The share of simulated values below the observed one, from 0 to 1."
---

**In one line:** Where the real value falls among its simulations.

## From first principles
Simulate 250 data sets from the fitted model. For each point, count how many simulated values fall below the observed one. If the model is right, the observed value is just one more draw, equally likely anywhere, so scaled residuals are [[Uniform Distribution|uniform]].

![[fig_dharma_idea.png]]

BK1001: 138 of 250 below and 33 tied at 11, so its residual is between 0.55 and 0.68.

## Connections
- **Builds on:** [[Simulation]], [[Residual]]
- **Leads to:** [[Uniform Distribution]], [[QQ Plot]], [[KS Test]]

---
*Map:* [[MOC - Model Checking]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
