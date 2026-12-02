---
title: "Property Variance"
type: atomic
tags:
  - atomic
  - glms-and-mixed-models
aliases:
  - "\u03c3\u00b2"
  - "Site variance"
  - "Variance component"
  - "SiteVar"
description: "The variance of the property random intercepts: how much properties differ."
---

**In one line:** One number for how different properties are.

| Response | Null model M0 | Best model | Drop |
|:--|:--:|:--:|:--:|
| All species | 0.0169 | 0.0081 (M3c) | 52% |
| Focal | 0.216 | 0.090 (M3a) | 58% |

## From first principles
σ = √σ². About 95% of properties lie within exp(±1.96σ) of average. All species M0: ×0.78 to ×1.29; M3c: ×0.84 to ×1.19. Focal M0: ×0.40 to ×2.49; M3a: ×0.56 to ×1.80.

## Watch out
From five properties, this is rough. Say "roughly half".

## Connections
- **Builds on:** [[Random Effect]], [[Variance]]
- **Leads to:** [[How the shrinking property variance answers the property question]], [[VarCorr()]]

---
*Map:* [[MOC - GLMs and Mixed Models]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
