---
title: "Laplace Approximation"
type: atomic
tags:
  - atomic
  - glms-and-mixed-models
aliases:
  - "Laplace"
description: "The shortcut glmer() uses to calculate the fit of a GLMM."
---

**In plain words:** The Laplace approximation is a math shortcut that `glmer()` uses because the exact calculation is impossible.

## What it means
To score a GLMM, the computer would have to average over every possible value of each property's baseline, which has no exact formula. The Laplace method approximates it well. It is the default in `glmer()`, and you do not need to explain it in your talk.

## Related
- **Read first:** [[GLMM]], [[Likelihood]]
- **Read next:** [[Optimizer]], [[lme4 and glmer()]]

---
*Map:* [[MOC - GLMs and Mixed Models]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
