---
title: "Output Files"
type: code
tags:
  - code
  - r-code
description: "Every results file and figure the analysis script writes, and which lines make it."
---

The numbers are shown in [[Results Tables]]; the figures in [[MOC - Figures and Results]].


| File | Made by (analysis script lines) | What is in it |
|:---|:-:|:---|
| RichnessBySite_Summary.csv | 87 to 98 | Points, mean, variance and variance-to-mean ratio of both responses by property |
| HabitatCorrelations_Spearman.csv | 105 to 112 | Spearman correlations among the five habitat covariates |
| ModelConvergence.csv | 161 to 173 | `Singular` and `ConvergenceMessage` for all 16 Poisson models |
| ModelSelection_Richness.csv | 177, 183 to 184 | AICc table, all species: coefficients, df, logLik, AICc, delta, weight |
| ModelSelection_FocalRichness.csv | 179, 185 to 186 | AICc table, focal species |
| ModelSelection_GenPoisson_Sensitivity.csv | 240 to 262 | AICc tables of the generalized Poisson refits, both responses |
| TopModel_Diagnostics.csv | 267 to 288 | Dispersion ratio and p, DHARMa dispersion and KS p-values, Moran's I, generalized Poisson dispersion index |
| TopModel_Coefficients.csv | 297 to 322 | Estimates, SEs, z, p, CIs and rate ratios for every model within 2 AICc of the best |
| SiteVariance_Explained.csv | 328 to 336 | Property variance in the null and best models, and the percent explained |
| PropertyEffects.csv | 341 to 355 | Each property's random intercept and rate ratio, null and best models |
| SessionInfo.txt | 490 to 494 | R and package versions |
| DHARMa_Residuals_Richness.png | 213 to 215 | DHARMa plot, best all-species model |
| DHARMa_Residuals_FocalRichness.png | 216 to 218 | DHARMa plot, best focal model |
| TopModel_RateRatios_Dotplot.png | 483 to 484 | Rate ratio dot plot (paper Figure 2) |
| TopModel_PredictedRichness.png | 485 to 486 | Prediction curves (paper Figure 3) |
| RichnessBySite_Boxplot.png | 481 to 482 | Richness by property (paper Figure 1) |


---
*Map:* [[MOC - R Code]] · [[Full Wrangling Script]] · [[Full Analysis Script]] · [[Start Here]]
