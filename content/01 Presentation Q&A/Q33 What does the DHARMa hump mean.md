---
title: "What do the DHARMa plots show?"
type: question
tags:
  - question
  - presentation-q-a
description: "The simulation check, the bunching and the hump."
---

## Say this
> DHARMa checks a model by simulating 250 fake data sets from it and asking where each real point falls among its fakes. If the model is right, the real points should be spread evenly among the fakes. For all species the overall fit was acceptable, but the points bunched toward the middle, which is the tight spread again, and there was a slight hump: the model under-predicts middle-range points and over-predicts at the extremes. That suggests some effect levels off instead of changing at a constant rate. A more flexible model, a GAM, would fix that.

## Numbers
All species: overall test p = 0.11, outlier test p = 0.1, middle-line test significant. Focal: overall test p = 0.017, outlier test p = 0.82, middle-line test significant.

![[DHARMa_Residuals_Richness.png]]

## Words to know
[[Simulation]] · [[Scaled Residual]] · [[Uniform Distribution]] · [[QQ Plot]] · [[KS Test]] · [[Quantile Test]] · [[Nonlinearity]] · [[Generalized Additive Model]]

Related: [[Figure - DHARMa Residuals]] · [[Q31 Is there spatial autocorrelation]]

---
*Map:* [[MOC - Presentation Q&A]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
