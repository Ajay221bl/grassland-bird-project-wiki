---
title: "Figure - DHARMa Residuals"
type: result
tags:
  - result
  - figures-and-results
aliases:
  - "DHARMa_Residuals_Richness"
  - "DHARMa_Residuals_FocalRichness"
description: "DHARMa simulated-residual plots for the two best models."
---

**In plain words:** These plots check whether the best models fit the data well. DHARMa simulates fake data from the model and compares it with the real data. If the model fits, the points follow the straight line on the left and the curves on the right are flat.

## All species (M3c)
![[DHARMa_Residuals_Richness.png]]
Left: the points stay close to the diagonal line, so the overall shape is fine (KS test p = 0.11), but the spread test flags that the counts vary less than expected. Right: some curves are red and bend into a hump, so the model misses a little pattern (quantile test significant).

## Focal species (M3a)
![[DHARMa_Residuals_FocalRichness.png]]
The shape test is significant (KS p = 0.017) and one curve is red and rises slightly. No problem with outliers (p = 0.82).

## What it means
Both models' counts vary less than Poisson expects (underdispersion), which makes the results cautious. The hump hints that a habitat effect may level off instead of following a straight line. No outlier problem.

## Related
[[DHARMa]] · [[Scaled Residual]] · [[QQ Plot]] · [[Quantile Test]] · [[Nonlinearity]] · [[Q33 What does the DHARMa hump mean]]

---
*Map:* [[MOC - Figures and Results]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
