---
title: "Your data are underdispersed. Is a Poisson model still OK?"
type: question
tags:
  - question
  - presentation-q-a
description: "Why underdispersion makes the results conservative."
---

## Say this
> Yes, with a caveat I checked. Richness is naturally underdispersed: it is a sum of yes-or-no outcomes, each species found or not, so its variance is smaller than its mean. My dispersion ratios were 0.73 and 0.61. A Poisson model then overstates uncertainty, so its intervals are too wide and my results are conservative. To be sure, I refit all models with a generalized Poisson that models the underdispersion, and the rankings were identical.

## Why richness is underdispersed, in one line
Mean = Σp, variance = Σp(1 − p), which is always smaller. Twenty species each found half the time: mean 10, variance 5.

## The chain underneath
[[Dispersion Ratio]] → [[Underdispersion]] → [[Conservative Inference]] → [[Generalized Poisson Distribution]] → [[Sensitivity Analysis]]. See [[Why species richness is underdispersed]].

Related: [[Q30 Why not negative binomial]] · [[Q31 Is there spatial autocorrelation]]

---
*Map:* [[MOC - Presentation Q&A]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
