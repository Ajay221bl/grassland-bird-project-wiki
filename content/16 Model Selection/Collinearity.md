---
title: "Collinearity"
type: atomic
tags:
  - atomic
  - model-selection
aliases:
  - "Collinear"
  - "Multicollinearity"
description: "Two predictors carrying nearly the same information."
---

**In one line:** Collinear predictors fight over the same credit.

## From first principles
If two predictors move together, the model can't tell whose effect is whose. Estimates swing, SEs balloon.

## In this project
Spatial covariance scales correlated up to 0.76, so one scale per model. Cover vs spatial covariance ≤ |0.39| and tree vs scrub −0.02, so they can share a model.

## Connections
- **Builds on:** [[Correlation]], [[Spearman's Rank Correlation]]
- **Leads to:** [[Q24 Why not all three scales in one model]], [[Amount versus arrangement of trees]]

---
*Map:* [[MOC - Model Selection]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
