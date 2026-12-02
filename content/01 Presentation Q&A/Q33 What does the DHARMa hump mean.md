---
title: "What do the DHARMa residual plots show?"
type: question
tags:
  - question
  - presentation-q-a
description: "Simulated residuals, the hump and what it implies."
---

## Say this
> DHARMa simulates 250 new data sets from the fitted model and asks where each real observation falls among its simulations. If the model is right, those positions are uniform. My all-species residuals were uniform overall, KS p = 0.11, but bunched toward the middle, which is the underdispersion, and the middle quantile line formed a hump: the model under-predicts mid-range points and over-predicts at the extremes. A straight line on the log scale cannot bend, so some effect probably levels off. Smooth terms in a GAM would fix that.

## Numbers
All species: KS p 0.11, outlier p 0.1, quantile test significant. Focal: KS p 0.017, outlier p 0.82, quantile test significant.

![[DHARMa_Residuals_Richness.png]]

## The chain underneath
[[Simulation]] → [[Scaled Residual]] → [[Uniform Distribution]] → [[QQ Plot]], [[KS Test]], [[Quantile Test]] → [[Nonlinearity]] → [[Generalized Additive Model]].

Related: [[Figure - DHARMa Residuals]] · [[Q31 Is there spatial autocorrelation]]

---
*Map:* [[MOC - Presentation Q&A]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
