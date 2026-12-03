---
title: "GLMM"
type: atomic
tags:
  - atomic
  - glms-and-mixed-models
aliases:
  - "Generalized linear mixed model"
  - "Mixed model"
description: "A GLM with random effects: the right distribution for the data plus a baseline for each group."
---

**In plain words:** A GLMM (generalized linear mixed model) is a count model (GLM) that also gives each group its own baseline (random effect).

## What it means
- **Generalized:** the response is not bell-shaped (here, a Poisson count with a log link).
- **Mixed:** it mixes fixed effects (habitat, wind, sky) and random effects (property baselines).

Your best all-species model:
species ~ Poisson(expected); log(expected) = starting value + spatial covariance + tree cover + scrub cover + wind + sky + property baseline.

## In this project
All 16 models (8 for each response) have this form and were fitted with the R function `glmer()`.

## Related
- **Read first:** [[Generalized Linear Model]], [[Random Intercept]]
- **Read next:** [[Laplace Approximation]], [[lme4 and glmer()]], [[Q37 What is a GLMM]]

---
*Map:* [[MOC - GLMs and Mixed Models]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
