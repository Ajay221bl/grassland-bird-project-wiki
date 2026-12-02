---
title: "MOC - Model Selection"
type: moc
tags:
  - moc
description: "Hypotheses as models, AIC and AICc, weights and the traps."
---

Competing explanations become competing models. AICc scores each on fit minus the cost of complexity. This map shows how the eight models were built and read.

## Why compare models
- [[Model Selection]]: Choosing among models by weighing fit against complexity.
- [[Overfitting]]: Fitting the noise of one data set, so new data are predicted badly.
- [[Parsimony]]: Prefer the simplest model that explains the data well.
- [[Exploration, Inference and Prediction]]: Three goals of modeling, each with its own best practice (Tredennick et al. 2021).
- [[Information-Theoretic Approach]]: Comparing a set of models with a criterion such as AICc instead of significance tests.
- [[Kullback-Leibler Information]]: A measure of information lost when one distribution approximates another.

## The hypotheses and the models
- [[Hypothesis]]: A proposed explanation that makes testable predictions.
- [[H1 Property Identity]]: Richness differs among properties for reasons beyond the measured habitat.
- [[H2 Local Habitat]]: Richness depends on the habitat around each point; property differences mostly reflect habitat.
- [[Candidate Model Set]]: The models chosen in advance to represent the hypotheses.
- [[Null Model (M0)]]: The model with no habitat terms: wind, sky and the property random intercept.
- [[Model M1 Cover]]: Tree cover and scrub cover within 50 m, plus wind, sky and property.
- [[Models M2a to M2c]]: Spatial covariance at one scale alone, plus wind, sky and property.
- [[Models M3a to M3c]]: Spatial covariance at one scale plus tree and scrub cover, plus wind, sky and property.

## The scoring
- [[AIC]]: −2 log L + 2K: lack of fit plus a penalty of 2 per parameter. Lower is better.
- [[AICc]]: AIC + 2K(K + 1)/(n − K − 1): AIC with a small-sample correction.
- [[K Number of Parameters]]: The count of estimated parameters, including the intercept and the random-effect variance.
- [[Sample Size n]]: The number of observations: 376 points.
- [[Delta AICc]]: A model's AICc minus the lowest AICc in the set.
- [[Akaike Weight]]: Relative support for a model within the set, from 0 to 1, summing to 1.
- [[Evidence Ratio]]: The ratio of two models' Akaike weights, exp(ΔΔ/2).

## Traps
- [[Two-Unit Rule]]: Models within about 2 AICc units of the best are treated as similarly supported.
- [[Uninformative Parameter]]: A parameter that explains little but lands its model within about 2 AICc of the best.
- [[Stepwise Selection]]: Building models step by step from the winners of earlier comparisons.
- [[Collinearity]]: Two predictors carrying nearly the same information.
- [[Model Averaging]]: Combining estimates from several models weighted by Akaike weight.

## Insights
- [[Why competing hypotheses become competing models]]: Turning H1 and H2 into a fair contest.
- [[Why fit must pay rent for complexity]]: The logic of AIC and parsimony.
- [[Why the models were written down before fitting]]: A priori candidate sets versus stepwise selection.
- [[Why a clear effect can live inside an unclear model ranking]]: Focal species: unclear best model, crystal-clear tree effect.
- [[Why every model must use the same rows]]: AICc comparisons need identical data.

## Related maps
[[MOC - GLMs and Mixed Models]] · [[MOC - Model Checking]] · [[MOC - Figures and Results]] · [[Start Here]] · [[Learning Path]]
