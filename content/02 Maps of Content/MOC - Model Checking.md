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
- [[Model Assumptions]]: The conditions that must hold for a model's results to be trustworthy.
- [[Pearson Residual]]: (observed − expected) divided by the square root of expected.
- [[Residual Degrees of Freedom]]: Number of observations minus number of estimated parameters.

## Dispersion
- [[Generalized Poisson Distribution]]: A count distribution whose spread can be smaller or larger than its average.
- [[Sensitivity Analysis]]: Re-running the analysis with a different reasonable choice to see whether the conclusions change.
- [[Conservative Inference]]: Uncertainty ranges that are wider than they need to be, so the results claim less certainty than they could.

## Simulated residuals
- [[Simulation]]: Making artificial data from a model to see what it predicts.
- [[DHARMa]]: An R package that checks models by comparing real data with data simulated from the model (Hartig 2026).
- [[Scaled Residual]]: Where a real value falls among the model's simulated values, from 0 to 1.
- [[Uniform Distribution]]: Every value in a range equally likely; a flat shape.
- [[QQ Plot]]: A plot of residuals against where they should be under a perfect model; a good fit follows the diagonal line.
- [[KS Test]]: A test of whether the residuals are spread evenly (uniformly) as expected.
- [[Outlier Test]]: A test of whether too many points fall outside all the simulated values.
- [[Quantile Regression]]: Lines fitted to the 25th, 50th and 75th percentiles of the residuals.
- [[Quantile Test]]: DHARMa's test of whether the residuals drift up or down as the predictions change.
- [[Nonlinearity]]: An effect that is curved rather than straight on the model's scale.

## Space
- [[Spatial Autocorrelation]]: Nearby points being more alike than the model expects.
- [[Tobler's First Law]]: "Everything is related to everything else, but near things are more related than distant things" (Tobler 1970).
- [[Moran's I]]: A measure of how similar nearby values are; 0 means no similarity.
- [[Inverse-Distance Weights]]: Weighting neighbors by 1 divided by distance, so close neighbors count more.
- [[Map Projection]]: Converting latitude and longitude into flat x-y coordinates in meters.

## Insights
- [[Why species richness is underdispersed]]: A species can only be counted once, so the count can't spread out as much as Poisson expects.
- [[Why two diagnostic problems partly cancel]]: One problem makes the error bars too wide, the other makes them slightly too narrow.

## Related maps
[[MOC - Model Selection]] · [[MOC - Advanced Methods]] · [[Start Here]] · [[Learning Path]]
