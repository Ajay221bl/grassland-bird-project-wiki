---
title: "Spatial Autocorrelation"
type: atomic
tags:
  - atomic
  - model-checking
aliases:
  - "Autocorrelation"
  - "Residual spatial autocorrelation"
description: "Nearby points being more similar than distant ones, beyond what predictors explain."
---

**In one line:** Neighbors share secrets the model doesn't know.

## From first principles
Close points share soil, landscape, management and even birds. If the predictors don't capture that, residuals of neighbors agree. Then points are partly redundant: intervals too narrow, and in extreme cases fake effects (Diniz-Filho et al. 2003).

## In this project
Weak but clear: Moran's I 0.050 and 0.042, p < 0.001. Mostly within properties.

## Connections
- **Builds on:** [[Tobler's First Law]], [[Independence]]
- **Leads to:** [[Moran's I]], [[Why two diagnostic problems partly cancel]]

---
*Map:* [[MOC - Model Checking]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
