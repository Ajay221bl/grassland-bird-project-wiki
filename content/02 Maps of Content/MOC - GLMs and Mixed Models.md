---
title: "MOC - GLMs and Mixed Models"
type: moc
tags:
  - moc
description: "The Poisson GLMM: link functions, rate ratios, random intercepts and fitting."
---

The model at the heart of the project, assembled one piece at a time: a line, a count distribution, a link, then a random intercept for property.

## From line to GLM
- [[Generalized Linear Model]]: A model with a distribution for the response, a linear predictor and a link function.
- [[Linear Predictor]]: η = β0 + β1x1 + β2x2 + ...; the straight-line part of a GLM.
- [[Link Function]]: The function connecting the expected response to the linear predictor.
- [[Log Link]]: log(λ) = η, so λ = exp(η): positive predictions and multiplicative effects.
- [[Rate Ratio]]: exp(β): the factor by which the expected count changes per unit of a predictor.
- [[Per-SD Effect]]: An effect expressed per standard deviation of a standardized predictor.

## Groups and random effects
- [[Fixed Effect]]: A parameter estimated freely, such as the slope for tree cover.
- [[Random Effect]]: Group-level deviations treated as draws from a distribution with an estimated variance.
- [[Random Intercept]]: Site); Random intercept for property
- [[Grouping Variable]]: The variable that defines groups for a random effect.
- [[Property Variance]]: The variance of the property random intercepts: how much properties differ.
- [[Partial Pooling]]: Each group's estimate is a compromise between its own data and the overall average.
- [[Complete Pooling]]: Ignoring groups: one intercept for everything.
- [[No Pooling]]: Estimating each group separately, using only its own data.
- [[Shrinkage]]: The pulling of group estimates toward the overall average in partial pooling.
- [[GLMM]]: A GLM with random effects.

## Fitting
- [[Laplace Approximation]]: The method glmer() uses to approximate the likelihood of a GLMM.
- [[Optimizer]]: The algorithm that searches for the parameter values maximizing the likelihood.
- [[bobyqa]]: A derivative-free optimizer used by the project's glmer fits.
- [[Convergence]]: The optimizer reaching a stable best set of parameter values.
- [[Singular Fit]]: A fit in which a variance is estimated at a boundary such as zero.
- [[Hessian]]: The curvature of the log-likelihood at its peak.

## Detection and confounding
- [[Detection Covariate]]: A variable that affects whether birds are detected rather than whether they are present.
- [[Confounding]]: Two variables change together, so their effects cannot be separated.
- [[Categorical Variable (Factor)]]: A variable with a fixed set of categories rather than amounts.

## Predictions
- [[Model Matrix]]: The table of predictor values, with a column of 1s for the intercept, that multiplies the coefficients.
- [[Variance-Covariance Matrix]]: The matrix of variances and covariances of the estimated coefficients.
- [[Prediction Curve and Confidence Band]]: Model predictions across a covariate's range with a 95% band, other covariates held at their means.

## Insights
- [[Why Poisson instead of a straight line]]: Counts have rules a straight line breaks; a Poisson GLM obeys them.
- [[How LM, GLM and GLMM are one family]]: Three models, one idea, each adding one fix.
- [[Why the random intercept moved from point to property]]: The design change from the Project Report to the Final Draft.
- [[How the shrinking property variance answers the property question]]: Reading habitat's contribution from σ².
- [[Why five properties make the variance rough]]: The limit of estimating a variance from five groups.
- [[Why no statistics can separate property from year]]: Confounding is a design problem.

## Related maps
[[MOC - Statistics Foundations]] · [[MOC - Model Selection]] · [[MOC - Model Checking]] · [[Start Here]] · [[Learning Path]]
