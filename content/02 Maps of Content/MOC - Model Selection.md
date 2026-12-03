---
title: "MOC - Model Selection"
type: moc
tags:
  - moc
description: "Hypotheses as models, AIC and AICc, weights and the traps."
---

Competing explanations become competing models. AICc scores each on fit minus the cost of complexity. This map shows how the eight models were built and read.

## Why compare models
- [[Model Selection]]: Choosing among models by balancing how well they fit against how complicated they are.
- [[Overfitting]]: A model so complex that it fits the random noise in this data set and predicts new data badly.
- [[Parsimony]]: Prefer the simplest model that explains the data well.
- [[Exploration, Inference and Prediction]]: Three reasons to build a model, each with its own best methods (Tredennick et al. 2021).
- [[Information-Theoretic Approach]]: Comparing a set of models with a score like AICc instead of testing each effect against zero.
- [[Kullback-Leibler Information]]: A measure of how much information is lost when a model stands in for the truth.

## The hypotheses and the models
- [[Hypothesis]]: A proposed explanation that makes predictions you can check.
- [[H1 Property Identity]]: The number of species differs between properties for reasons beyond the habitat you measured.
- [[H2 Local Habitat]]: The number of species depends on the habitat around each point; property differences mostly reflect habitat.
- [[Candidate Model Set]]: The models chosen in advance to represent the hypotheses.
- [[Null Model (M0)]]: The model with no habitat: just wind, sky and the property baselines.
- [[Model M1 Cover]]: Tree cover and scrub cover within 50 m, plus wind, sky and property.
- [[Models M2a to M2c]]: Spatial covariance at one window size alone, plus wind, sky and property.
- [[Models M3a to M3c]]: Spatial covariance at one window plus tree and scrub cover, plus wind, sky and property.

## The scoring
- [[AIC]]: A model score: lack of fit plus 2 points for each parameter. Lower is better.
- [[AICc]]: AIC with an extra penalty for small samples.
- [[K Number of Parameters]]: The number of numbers a model estimates, including the starting value and the property variance.
- [[Sample Size n]]: The number of observations: here, 376 points.
- [[Delta AICc]]: How far a model's AICc is behind the best model's.
- [[Akaike Weight]]: Each model's share of the support among the models compared; all weights add up to 1.
- [[Evidence Ratio]]: How many times better supported one model is than another.

## Traps
- [[Two-Unit Rule]]: Models within about 2 AICc points of the best are treated as about equally good.
- [[Uninformative Parameter]]: An extra ingredient that adds little but still leaves its model close to the best.
- [[Stepwise Selection]]: Choosing models in rounds, building each round on the winners of the last.
- [[Collinearity]]: Two predictors that carry nearly the same information.
- [[Model Averaging]]: Combining the estimates from several models, weighted by their Akaike weights.

## Insights
- [[Why competing hypotheses become competing models]]: How the two ideas (property versus habitat) were turned into a fair contest between models.
- [[Why fit must pay rent for complexity]]: Why a model with more terms can still lose: AIC charges a penalty for each term.
- [[Why the models were written down before fitting]]: All eight models were planned in advance instead of adding terms one at a time.
- [[Why a clear effect can live inside an unclear model ranking]]: For focal species the best model is a near tie, but every top model agrees about tree cover.
- [[Why every model must use the same rows]]: AICc can only compare models fitted to exactly the same points.

## Related maps
[[MOC - GLMs and Mixed Models]] · [[MOC - Model Checking]] · [[MOC - Figures and Results]] · [[Start Here]] · [[Learning Path]]
