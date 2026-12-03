---
title: "MOC - GLMs and Mixed Models"
type: moc
tags:
  - moc
description: "The Poisson GLMM: link functions, rate ratios, random intercepts and fitting."
---

The model at the heart of the project, assembled one piece at a time: a line, a count distribution, a link, then a random intercept for property.

## From line to GLM
- [[Generalized Linear Model]]: A model that keeps the "add up the effects" idea of a straight line but uses a distribution that fits the data, like Poisson for counts.
- [[Linear Predictor]]: The sum of the starting value and all the effects, on the log scale.
- [[Link Function]]: The function that connects the expected count to the sum of effects.
- [[Log Link]]: The model works on log(expected count), so predictions stay positive and effects multiply.
- [[Rate Ratio]]: exp(effect): the number the expected count is multiplied by for each step of a predictor.
- [[Per-SD Effect]]: An effect given per one standard deviation of a predictor.

## Groups and random effects
- [[Fixed Effect]]: An effect the model estimates directly, such as the effect of tree cover.
- [[Random Effect]]: Group differences treated as a sample from a bell curve, with one number for how much groups differ.
- [[Random Intercept]]: Site); Random intercept for property
- [[Grouping Variable]]: The variable that says which observations belong together, for a random effect.
- [[Property Variance]]: The variance of the property baselines: one number for how much properties differ.
- [[Partial Pooling]]: Each group's estimate is a compromise between its own data and the overall average.
- [[Complete Pooling]]: Ignoring the groups: one baseline for everything.
- [[No Pooling]]: Estimating each group completely separately.
- [[Shrinkage]]: Pulling group estimates toward the overall average, more so for groups with little data.
- [[GLMM]]: A GLM with random effects: the right distribution for the data plus a baseline for each group.

## Fitting
- [[Laplace Approximation]]: The shortcut glmer() uses to calculate the fit of a GLMM.
- [[Optimizer]]: The search method the computer uses to find the best-fitting model numbers.
- [[bobyqa]]: A reliable search method (optimizer) used for the project's models.
- [[Convergence]]: The search finished properly and found a stable best answer.
- [[Singular Fit]]: A fit where a variance comes out as exactly zero (or another edge value).
- [[Hessian]]: A check that the search really ended at a peak.

## Detection and confounding
- [[Detection Covariate]]: Something that affects whether birds are detected, not whether they are there.
- [[Confounding]]: Two things always change together, so their effects can't be told apart.
- [[Categorical Variable (Factor)]]: A variable whose values are categories (labels), not amounts.

## Predictions
- [[Model Matrix]]: The table of predictor values (plus a column of 1s) used to calculate predictions.
- [[Variance-Covariance Matrix]]: A table of how uncertain each estimated effect is and how their uncertainties are related.
- [[Prediction Curve and Confidence Band]]: The model's predictions across the range of one habitat measure, with a 95% band.

## Insights
- [[Why Poisson instead of a straight line]]: Species counts are whole numbers that can't go below zero; a Poisson model respects that and a straight line doesn't.
- [[How LM, GLM and GLMM are one family]]: A straight line, a straight line for counts, and a straight line for counts with group baselines: one idea built up in steps.
- [[Why the random intercept moved from point to property]]: The design change between the Project Report and the Final Draft.
- [[How the shrinking property variance answers the property question]]: If adding habitat shrinks the differences between properties, those differences were partly habitat.
- [[Why five properties make the variance rough]]: With only five properties, the "52%" is a rough estimate.
- [[Why no statistics can separate property from year]]: Each property was surveyed in only one year and one date window, so their effects are tangled together.

## Related maps
[[MOC - Statistics Foundations]] · [[MOC - Model Selection]] · [[MOC - Model Checking]] · [[Start Here]] · [[Learning Path]]
