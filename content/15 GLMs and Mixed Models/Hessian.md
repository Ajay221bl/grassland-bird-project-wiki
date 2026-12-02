---
title: "Hessian"
type: atomic
tags:
  - atomic
  - glms-and-mixed-models
aliases:
  - "pdHess"
description: "The curvature of the log-likelihood at its peak."
---

**In one line:** A proper peak curves downward in every direction.

## From first principles
At a true maximum the surface bends down every way. "Positive definite Hessian" (glmmTMB's `pdHess = TRUE`) confirms that. Its inverse also gives the standard errors.

## In this project
Checked for the generalized Poisson fits (printed in the console).

## Connections
- **Builds on:** [[Optimizer]]
- **Leads to:** [[glmmTMB]], [[Variance-Covariance Matrix]]

---
*Map:* [[MOC - GLMs and Mixed Models]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
