---
title: "Generalized Linear Model"
type: atomic
tags:
  - atomic
  - glms-and-mixed-models
aliases:
  - "GLM"
  - "GLMs"
description: "A model that keeps the \"add up the effects\" idea of a straight line but uses a distribution that fits the data, like Poisson for counts."
---

**In plain words:** A generalized linear model (GLM) is a regression that works for data that are not bell-shaped, such as counts.

## What it means
A GLM has three parts:
1. A **distribution** that suits the data (Poisson for counts).
2. A **sum of effects** ([[Linear Predictor]]), built just like a straight-line model.
3. A **link** ([[Link Function]]) that connects that sum to the expected count, so predictions stay sensible (for counts: positive).

You keep the simplicity of adding up effects, but use the right distribution for your data.

## In this project
Poisson distribution with a log link. Add a separate baseline for each property and it becomes a [[GLMM]].

## Related
- **Read first:** [[Linear Model]], [[Poisson Distribution]]
- **Read next:** [[Linear Predictor]], [[Link Function]], [[GLMM]], [[How LM, GLM and GLMM are one family]]

---
*Map:* [[MOC - GLMs and Mixed Models]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
