---
title: "Variance-Covariance Matrix"
type: atomic
tags:
  - atomic
  - glms-and-mixed-models
aliases:
  - "vcov"
  - "V"
description: "The matrix of variances and covariances of the estimated coefficients."
---

**In one line:** How uncertain each coefficient is, and how their errors move together.

## In this project
SE of a prediction on the log scale = √diag(X V Xᵀ), computed as `sqrt(rowSums((X %*% V) * X))`.

## Connections
- **Builds on:** [[Covariance]], [[Standard Error]]
- **Leads to:** [[Prediction Curve and Confidence Band]]

---
*Map:* [[MOC - GLMs and Mixed Models]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
