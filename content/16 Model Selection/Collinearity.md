---
title: "Collinearity"
type: atomic
tags:
  - atomic
  - model-selection
aliases:
  - "Collinear"
  - "Multicollinearity"
description: "Two predictors that carry nearly the same information."
---

**In plain words:** Collinearity means two predictors are so closely related that the model can't tell their effects apart.

## What it means
If two predictors always rise and fall together, the model cannot tell which one deserves the credit. Their estimates swing around and their uncertainty grows large.

## In this project
The three window sizes are related (correlation up to 0.76), so each model uses only one. Cover versus spatial covariance (at most 0.39) and tree versus scrub (−0.02) are weakly related, so they can share a model.

## Related
- **Read first:** [[Correlation]], [[Spearman's Rank Correlation]]
- **Read next:** [[Q24 Why not all three scales in one model]], [[Amount versus arrangement of trees]]

---
*Map:* [[MOC - Model Selection]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
