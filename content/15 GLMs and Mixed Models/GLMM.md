---
title: "GLMM"
type: atomic
tags:
  - atomic
  - glms-and-mixed-models
aliases:
  - "Generalized linear mixed model"
  - "Mixed model"
description: "A GLM with random effects."
---

**In one line:** Right distribution for the data, plus structure for the groups.

## From first principles
"Generalized": non-normal response and a link. "Mixed": fixed effects plus random effects.

CumRichness ~ Poisson(λ); log(λ) = β0 + β1 SpCov27_z + β2 Tree50_z + β3 Scrub50_z + β4 WindMean + β5 SkyMean + uⱼ; uⱼ ~ Normal(0, σ²).

## In this project
All 16 models (8 per response) have this form, fit with `glmer()`.

## Connections
- **Builds on:** [[Generalized Linear Model]], [[Random Intercept]]
- **Leads to:** [[Laplace Approximation]], [[lme4 and glmer()]], [[Q37 What is a GLMM]]

---
*Map:* [[MOC - GLMs and Mixed Models]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
