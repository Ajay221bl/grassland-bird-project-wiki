---
title: "Learning Path"
type: guide
tags:
  - guide
  - start-here
description: "Eight stages from zero to the full project, in order."
---

> Read the stages in order the first time. Each stage only uses ideas from the stages before it.

## Stage 0: the night before the presentation
If time is short, do only this: [[Presentation Q&A Cheat Sheet]] → [[Q48 What would Dr Roberts ask]] → [[Project Overview]] → [[Results Tables]].

## Stage 1: the ecological question
Why anyone cares.
[[Grassland]] → [[Disturbance]] → [[Woody Encroachment]] → [[Grassland Birds]] → [[Grassland Bird Decline]] → [[Edge]] → [[Tree Avoidance]] → [[Grassland Core]] → [[Generalist Species]] → [[Specialist Species]] → [[Species Richness]] → [[Focal Species]] → [[The Five Properties]]
Insight: [[Why total richness misleads conservation]]

## Stage 2: how the data were collected
[[Point Count]] → [[Survey Point]] → [[Distance Band]] → [[Fly-over]] → [[Point-Visit]] → [[Repeat Visits]] → [[Imperfect Detection]] → [[Wind (Beaufort Scale)]] → [[Sky Code]] → [[Observer]] → [[USGS Data Release]]
Insight: [[Why observed richness is not true richness]]

## Stage 3: measuring habitat
[[Remote Sensing]] → [[Pixel]] → [[Percent Cover]] → [[Covariance]] → [[Window Size]] → [[Spatial Covariance]] → [[Tree-Grass Boundary]] → [[Tree Cover]] → [[Scrub Cover]]
Insights: [[How spatial covariance reads a landscape]], [[Amount versus arrangement of trees]]

## Stage 4: from records to one row per point
[[Tidy Data]] → [[Data Pipeline]] → [[Ground Count]] → [[Stray Spaces in Codes]] → [[First-Visit Rule]] → [[HO55 Data-Entry Fix]] → [[Complete-Case Analysis]] → [[Cumulative Richness]] → [[Standardization (z-score)]] → [[Independence]] → [[Pseudoreplication]] → [[Sampling Unit]] → [[ptClean]]
Insight: [[Why two layers of dependence need two fixes]]

## Stage 5: statistics from zero
[[Statistical Model]] → [[Mean]] → [[Variance]] → [[Standard Deviation]] → [[Probability Distribution]] → [[Count Data]] → [[Poisson Distribution]] → [[Dispersion Ratio]] → [[Underdispersion]] → [[Linear Model]] → [[Likelihood]] → [[Log-Likelihood]] → [[Maximum Likelihood]] → [[Standard Error]] → [[Confidence Interval]]
Insights: [[Why Poisson instead of a straight line]], [[Why species richness is underdispersed]]

## Stage 6: the GLMM
[[Generalized Linear Model]] → [[Linear Predictor]] → [[Log Link]] → [[Rate Ratio]] → [[Per-SD Effect]] → [[Fixed Effect]] → [[Random Effect]] → [[Random Intercept]] → [[Property Variance]] → [[Partial Pooling]] → [[GLMM]] → [[Convergence]] → [[Singular Fit]] → [[Detection Covariate]] → [[Confounding]]
Insights: [[How LM, GLM and GLMM are one family]], [[Why the random intercept moved from point to property]], [[Why no statistics can separate property from year]]

## Stage 7: choosing among models
[[Hypothesis]] → [[H1 Property Identity]] → [[H2 Local Habitat]] → [[Candidate Model Set]] → [[Overfitting]] → [[Parsimony]] → [[AIC]] → [[AICc]] → [[Delta AICc]] → [[Akaike Weight]] → [[Uninformative Parameter]] → [[Stepwise Selection]] → [[Collinearity]]
Insights: [[Why competing hypotheses become competing models]], [[Why fit must pay rent for complexity]], [[Why a clear effect can live inside an unclear model ranking]], [[How the shrinking property variance answers the property question]]

## Stage 8: checking, and what comes next
[[Model Diagnostics]] → [[Generalized Poisson Distribution]] → [[Sensitivity Analysis]] → [[DHARMa]] → [[Scaled Residual]] → [[Quantile Test]] → [[Nonlinearity]] → [[Spatial Autocorrelation]] → [[Moran's I]] → [[Occupancy Model]] → [[Generalized Additive Model]] → [[Bayesian Statistics]]
Insights: [[Why two diagnostic problems partly cancel]], [[Every weakness points to its next method]]

## Then: the code
[[How to Run the Project]] → [[R Building Blocks in the Scripts]] → [[Wrangling Script Walkthrough]] → [[Analysis Script Walkthrough]]

## Connections
[[Start Here]] · [[Glossary A to Z]] · [[MOC - Molecular Insights]]
