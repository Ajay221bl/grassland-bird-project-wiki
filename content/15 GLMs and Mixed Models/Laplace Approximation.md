---
title: "Laplace Approximation"
type: atomic
tags:
  - atomic
  - glms-and-mixed-models
aliases:
  - "Laplace"
description: "The method glmer() uses to approximate the likelihood of a GLMM."
---

**In one line:** A shortcut for an integral with no exact answer.

## From first principles
The likelihood of a GLMM must average over every value each property effect could take: an integral with no closed form. Laplace approximates it with a bell shape at its peak. It is glmer's default.

## Connections
- **Builds on:** [[GLMM]], [[Likelihood]]
- **Leads to:** [[Optimizer]], [[lme4 and glmer()]]

---
*Map:* [[MOC - GLMs and Mixed Models]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
