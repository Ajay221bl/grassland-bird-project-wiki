---
title: "Hessian"
type: atomic
tags:
  - atomic
  - glms-and-mixed-models
aliases:
  - "pdHess"
description: "A check that the search really ended at a peak."
---

**In plain words:** The Hessian check confirms the model fit ended at a true best point, not a flat spot.

## What it means
At a real peak, the fit gets worse in every direction you move. The check "pdHess = TRUE" confirms that. The same calculation also gives the standard errors.

## In this project
Checked for the generalized Poisson models (printed in the R console).

## Related
- **Read first:** [[Optimizer]]
- **Read next:** [[glmmTMB]], [[Variance-Covariance Matrix]]

---
*Map:* [[MOC - GLMs and Mixed Models]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
