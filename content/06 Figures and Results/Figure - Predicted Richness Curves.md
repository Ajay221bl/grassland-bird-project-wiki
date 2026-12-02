---
title: "Figure - Predicted Richness Curves"
type: result
tags:
  - result
  - figures-and-results
aliases:
  - "Figure 3"
  - "TopModel_PredictedRichness"
description: "Predicted richness with 95% bands across each habitat covariate in the best models (paper Figure 3)."
---

![[TopModel_PredictedRichness.png]]

## How to read it
Lines are predictions for an average property with other covariates at their means; ribbons are 95% bands from fixed-effect uncertainty; grey dots are observed points, jittered vertically.

## Endpoints
| Response | Covariate | From → To | Predicted |
|:--|:--|:--|:--:|
| All species | Spatial covariance 65.61 ha | −1,007 → +181 | 13.75 → 10.20 |
| All species | Tree cover | 0% → 100% | 10.8 → 12.2 |
| All species | Scrub cover | 0% → 100% | 11.1 → 14.4 |
| Focal | Tree cover | 0% → 100% | 1.21 → 0.35 |
| Focal | Spatial covariance 0.81 ha | −934 → +185 | 0.30 → 1.00 |

The focal spatial covariance band is wide at the negative end, where few points lie.

## Connections
[[Prediction Curve and Confidence Band]] · [[Model Matrix]] · [[Q27 Why do the two responses react oppositely to trees]]

---
*Map:* [[MOC - Figures and Results]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
