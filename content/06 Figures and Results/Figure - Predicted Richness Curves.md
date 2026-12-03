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

**In plain words:** What the best models predict as each habitat variable goes from its lowest to its highest value.

![[TopModel_PredictedRichness.png]]

## How to read it
The line is the predicted species count for an average property, with everything else held at its average. The shaded band is the 95% range of that prediction. The grey dots are the real survey points.

## Endpoints
| Response | Covariate | From → To | Predicted |
|:--|:--|:--|:--:|
| All species | Spatial covariance 65.61 ha | −1,007 → +181 | 13.75 → 10.20 |
| All species | Tree cover | 0% → 100% | 10.8 → 12.2 |
| All species | Scrub cover | 0% → 100% | 11.1 → 14.4 |
| Focal | Tree cover | 0% → 100% | 1.21 → 0.35 |
| Focal | Spatial covariance 0.81 ha | −934 → +185 | 0.30 → 1.00 |

The focal spatial covariance band is wide at the negative end because few points have values there, so the model is unsure.

## Related
[[Prediction Curve and Confidence Band]] · [[Model Matrix]] · [[Q27 Why do the two responses react oppositely to trees]]

---
*Map:* [[MOC - Figures and Results]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
