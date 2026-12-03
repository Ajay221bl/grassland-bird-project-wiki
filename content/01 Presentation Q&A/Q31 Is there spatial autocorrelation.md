---
title: "Is there spatial autocorrelation, and does it matter?"
type: question
tags:
  - question
  - presentation-q-a
description: "Are nearby points more alike than the model expects?"
---

## Say this
> Yes, a little. Moran's I, a measure of how similar nearby points are, was 0.050 for all species and 0.042 for focal species, where 0 means none. That is small, though statistically clear. Nearby points on the same property share a bit more than my habitat measures capture. It makes my uncertainty ranges slightly too narrow, which is the opposite of the underdispersion effect, so the two partly cancel. The fix would be a model with a smooth map term, a GAM.

## If they ask more
- Properties are 18 to 164 km apart, and the typical distance between neighboring points is about 400 m, so the similarity is mostly among nearby points on the same property.
- With 376 points, even a small effect gets a tiny p-value. The size, 0.05, is what matters, and it is small.

## Words to know
[[Tobler's First Law]] · [[Spatial Autocorrelation]] · [[Moran's I]] · [[Inverse-Distance Weights]] · [[Why two diagnostic problems partly cancel]]

Related: [[Q29 Your data are underdispersed]] · [[Q33 What does the DHARMa hump mean]]

---
*Map:* [[MOC - Presentation Q&A]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
