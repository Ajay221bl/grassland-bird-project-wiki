---
title: "Generalized Linear Model"
type: atomic
tags:
  - atomic
  - glms-and-mixed-models
aliases:
  - "GLM"
  - "GLMs"
description: "A model with a distribution for the response, a linear predictor and a link function."
---

**In one line:** A GLM keeps the straight line but bends the world around it to fit the data.

## From first principles
Three parts. A distribution that suits the data (Poisson for counts). A [[Linear Predictor]], η = β0 + β1x1 + ..., built exactly like a straight-line model. A [[Link Function]] connecting the expected value to η. You keep the simplicity of lines and gain the honesty of the right distribution.

## In this project
Poisson family, log link. Add a random intercept and it becomes a [[GLMM]].

## Connections
- **Builds on:** [[Linear Model]], [[Poisson Distribution]]
- **Leads to:** [[Linear Predictor]], [[Link Function]], [[GLMM]], [[How LM, GLM and GLMM are one family]]

---
*Map:* [[MOC - GLMs and Mixed Models]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
