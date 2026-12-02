---
title: "Generalized Poisson Distribution"
type: atomic
tags:
  - atomic
  - model-checking
aliases:
  - "Generalized Poisson"
  - "genpois"
description: "A count distribution whose variance can be smaller or larger than its mean."
---

**In one line:** A Poisson with a dial for spread in either direction.

## From first principles
Adds one dispersion parameter (Consul and Jain 1973). Fit with glmmTMB.

## In this project
All 16 models refit. Same order of all eight models for both responses. All species: M3c w 0.99, runner-up Δ 11.3. Focal: M3a 0.64, M1 0.21. Variance-to-mean of best models 0.74 and 0.78. Lower AICc than Poisson (1,877.8 vs 1,891.1 for M3c), so the underdispersion is real.

## Connections
- **Builds on:** [[Underdispersion]], [[Poisson Distribution]]
- **Leads to:** [[Sensitivity Analysis]], [[glmmTMB]]

---
*Map:* [[MOC - Model Checking]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
