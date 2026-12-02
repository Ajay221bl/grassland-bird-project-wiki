---
title: "Why two diagnostic problems partly cancel"
type: molecular
tags:
  - molecular
  - molecular-insights
description: "Underdispersion widens intervals; autocorrelation narrows them."
---

## The question
Are the intervals right, given two known problems?

## Built from
- [[Underdispersion]], [[Conservative Inference]], [[Spatial Autocorrelation]], [[Moran's I]], [[Generalized Poisson Distribution]].

## The reasoning
1. Underdispersion: Poisson SEs too large → intervals too wide.
2. Spatial autocorrelation: points less independent than assumed → intervals too narrow.
3. They push in opposite directions, so they partly offset.
4. The generalized Poisson, which fixes the first, gives the same rankings.
5. The main effects sit well away from 1 (0.91 to 0.97; 0.56 to 0.75).

## Say it in two sentences
"The counts are underdispersed, which makes our intervals conservative, and the residuals are weakly autocorrelated, which makes them slightly narrow, so the two partly cancel. A generalized Poisson refit gave the same rankings and the main effects are well away from 1, so the conclusions hold, though a spatial model is the next improvement."

> [!tip] The insight
> Know which way each error pushes. Then you can say how wrong you might be, and in which direction.

---
*Map:* [[MOC - Molecular Insights]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
