---
title: "MOC - Model Checking"
type: moc
tags:
  - moc
description: "Diagnostics: dispersion, DHARMa, spatial autocorrelation, sensitivity."
---

Winning the AICc contest is not the same as being right. These notes check the winners.

## Assumptions and residuals
- [[Model Diagnostics]]: Checks of whether the best model's assumptions hold.
- [[Model Assumptions]]: The conditions under which a model's estimates and intervals are trustworthy.
- [[Pearson Residual]]: (observed − expected) / √expected.
- [[Residual Degrees of Freedom]]: n − K: observations minus estimated parameters.

## Dispersion
- [[Generalized Poisson Distribution]]: A count distribution whose variance can be smaller or larger than its mean.
- [[Sensitivity Analysis]]: Re-running an analysis with a different, defensible choice to see if conclusions change.
- [[Conservative Inference]]: Intervals wider than they should be, so conclusions understate certainty.

## Simulated residuals
- [[Simulation]]: Generating artificial data from a model to see what it predicts.
- [[DHARMa]]: R package that makes simulation-based residuals for any model (Hartig 2026).
- [[Scaled Residual]]: The share of simulated values below the observed one, from 0 to 1.
- [[Uniform Distribution]]: Every value in a range equally likely: flat.
- [[QQ Plot]]: Plots residuals against where they should be under a perfect model; good fits follow the diagonal.
- [[KS Test]]: Tests whether residuals follow the expected (uniform) distribution.
- [[Outlier Test]]: Tests whether too many observations fall outside all simulations.
- [[Quantile Regression]]: A regression line for a chosen percentile (here 25%, 50%, 75%) of the residuals.
- [[Quantile Test]]: DHARMa's test of whether residual quantiles drift with the predicted value.
- [[Nonlinearity]]: An effect that is not a straight line on the model's scale.

## Space
- [[Spatial Autocorrelation]]: Nearby points being more similar than distant ones, beyond what predictors explain.
- [[Tobler's First Law]]: "Everything is related to everything else, but near things are more related than distant things" (Tobler 1970).
- [[Moran's I]]: A measure of spatial autocorrelation; near 0 means none.
- [[Inverse-Distance Weights]]: Weights of 1/distance, so near neighbors count more.
- [[Map Projection]]: Converting latitude and longitude to flat x-y coordinates in meters.

## Insights
- [[Why species richness is underdispersed]]: A sum of yes/no outcomes has a ceiling.
- [[Why two diagnostic problems partly cancel]]: Underdispersion widens intervals; autocorrelation narrows them.

## Related maps
[[MOC - Model Selection]] · [[MOC - Advanced Methods]] · [[Start Here]] · [[Learning Path]]
