---
title: "Moran's I"
type: atomic
tags:
  - atomic
  - model-checking
aliases:
  - "Moran's I"
description: "A measure of how similar nearby values are; 0 means no similarity."
---

**In plain words:** Moran's I measures whether nearby points have similar leftovers. 0 = no pattern; positive = neighbors are alike.

## What it means
It compares each point's leftover with its neighbors' leftovers, giving closer neighbors more weight. If there were no spatial pattern at all, the expected value would be about −0.003.

## In this project
| | All species | Focal |
|:--|:--:|:--:|
| Moran's I | 0.050 | 0.042 |
| p | 0.00000001 | 0.000001 |

Clear but small. With 376 points even a small effect gets a tiny p-value.

## Related
- **Read first:** [[Spatial Autocorrelation]], [[Covariance]]
- **Read next:** [[Inverse-Distance Weights]], [[Map Projection]], [[Q31 Is there spatial autocorrelation]]

---
*Map:* [[MOC - Model Checking]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
