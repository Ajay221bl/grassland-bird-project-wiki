---
title: "Linear Predictor"
type: atomic
tags:
  - atomic
  - glms-and-mixed-models
aliases:
  - "\u03b7"
  - "eta"
description: "The sum of the starting value and all the effects, on the log scale."
---

**In plain words:** The linear predictor is where the model adds up the starting value and all the effects.

## What it means
On this scale, every effect simply adds. Nothing here needs to be positive or a whole number; the link function takes care of that afterwards.

## In this project
For the best all-species model (M3c):
η = 2.470 − 0.0611 × spatial covariance + 0.0445 × tree cover + 0.0520 × scrub cover − 0.182 × wind + 0.047 × sky + property baseline.
Then expected species = exp(η).

## Related
- **Read first:** [[Generalized Linear Model]], [[Slope]], [[Intercept]]
- **Read next:** [[Link Function]], [[Model Matrix]]

---
*Map:* [[MOC - GLMs and Mixed Models]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
