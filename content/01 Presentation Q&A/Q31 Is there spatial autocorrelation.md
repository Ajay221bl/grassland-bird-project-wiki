---
title: "Is there spatial autocorrelation, and does it matter?"
type: question
tags:
  - question
  - presentation-q-a
description: "Moran's I on the residuals."
---

## Say this
> Yes, weak but statistically clear. Moran's I of the residuals was 0.050 for all species and 0.042 for focal species, against an expectation of about −0.003, with p below 0.001. Nearby points within a property share a little more than my predictors capture. That makes my intervals slightly too narrow, the opposite direction from underdispersion, so the two partly offset each other. The fix would be a spatial smooth in a GAM.

## If they push
- Properties are 18 to 164 km apart and the median nearest-neighbor distance is about 400 m, so the autocorrelation is mostly among nearby points within a property.
- Small p-values are easy with 376 points. The size, I = 0.05, is small.
- Distances were computed on longitude and latitude as flat coordinates; a check in kilometers gave the same I to two decimals.

## The chain underneath
[[Tobler's First Law]] → [[Spatial Autocorrelation]] → [[Moran's I]] → [[Inverse-Distance Weights]]. See [[Why two diagnostic problems partly cancel]].

Related: [[Q29 Your data are underdispersed]] · [[Q33 What does the DHARMa hump mean]]

---
*Map:* [[MOC - Presentation Q&A]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
