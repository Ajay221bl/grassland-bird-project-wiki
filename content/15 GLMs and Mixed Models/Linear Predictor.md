---
title: "Linear Predictor"
type: atomic
tags:
  - atomic
  - glms-and-mixed-models
aliases:
  - "\u03b7"
  - "eta"
description: "\u03b7 = \u03b20 + \u03b21x1 + \u03b22x2 + ...; the straight-line part of a GLM."
---

**In one line:** The linear predictor is where the predictors add up.

## From first principles
Every effect adds on this scale. Nothing here needs to be a count or positive; the link function handles that.

## In this project
η = 2.470 − 0.0611·SpCov27_z + 0.0445·Tree50_z + 0.0520·Scrub50_z − 0.182·WindMean + 0.047·SkyMean + u (M3c). The prediction code computes it as X β.

## Connections
- **Builds on:** [[Generalized Linear Model]], [[Slope]], [[Intercept]]
- **Leads to:** [[Link Function]], [[Model Matrix]]

---
*Map:* [[MOC - GLMs and Mixed Models]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
