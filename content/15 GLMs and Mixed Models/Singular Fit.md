---
title: "Singular Fit"
type: atomic
tags:
  - atomic
  - glms-and-mixed-models
aliases:
  - "Singular"
  - "isSingular"
description: "A fit in which a variance is estimated at a boundary such as zero."
---

**In one line:** The model asked for structure the data can't support.

## From first principles
A variance can't be negative. If the best estimate is zero, the random effect adds nothing and the fit sits on the boundary. It signals an overly complex model.

## In this project
In the Project Report the point random intercept had zero variance for all species (−0.5 points). In the Final Draft: no singular fits.

## Connections
- **Builds on:** [[Convergence]], [[Random Effect]]
- **Leads to:** [[isSingular()]], [[Why the random intercept moved from point to property]]

---
*Map:* [[MOC - GLMs and Mixed Models]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
