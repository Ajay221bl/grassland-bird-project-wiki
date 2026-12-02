---
title: "Moran's I"
type: atomic
tags:
  - atomic
  - model-checking
aliases:
  - "Moran's I"
description: "A measure of spatial autocorrelation; near 0 means none."
---

**In one line:** Moran's I asks whether neighbors' residuals agree.

## From first principles
I = (n/W) × ΣΣ wᵢⱼ(rᵢ − r̄)(rⱼ − r̄) / Σ(rᵢ − r̄)². Large and positive when nearby points (big wᵢⱼ) are on the same side of the mean. Expected with none: −1/(n − 1) = −0.0027.

## In this project
| | All species | Focal |
|:--|:--:|:--:|
| Observed I | 0.050 | 0.042 |
| p | 1.2 × 10⁻⁸ | 1.3 × 10⁻⁶ |

## Connections
- **Builds on:** [[Spatial Autocorrelation]], [[Covariance]]
- **Leads to:** [[Inverse-Distance Weights]], [[Map Projection]], [[Q31 Is there spatial autocorrelation]]

---
*Map:* [[MOC - Model Checking]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
