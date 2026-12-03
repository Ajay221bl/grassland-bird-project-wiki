---
title: "Generalized Poisson Distribution"
type: atomic
tags:
  - atomic
  - model-checking
aliases:
  - "Generalized Poisson"
  - "genpois"
description: "A count distribution whose spread can be smaller or larger than its average."
---

**In plain words:** The generalized Poisson is a Poisson with an extra dial for spread, so it can handle data that are tighter (or looser) than a normal Poisson.

## What it means
It adds one extra number that controls the spread (Consul and Jain 1973). You fitted it with the R package glmmTMB.

## In this project
You refit all 16 models with it as a check. The rankings came out in the same order for both responses. All species: M3c still best, weight 0.99. Focal: M3a 0.64, M1 0.21. It estimated the variance at about three quarters of the mean (0.74 and 0.78). It also fit better than the plain Poisson (AICc 1,877.8 versus 1,891.1 for M3c), which confirms the tighter spread is real.

## Related
- **Read first:** [[Underdispersion]], [[Poisson Distribution]]
- **Read next:** [[Sensitivity Analysis]], [[glmmTMB]]

---
*Map:* [[MOC - Model Checking]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
