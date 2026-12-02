---
title: "Why every model must use the same rows"
type: molecular
tags:
  - molecular
  - molecular-insights
description: "AICc comparisons need identical data."
---

## The question
Why drop a point missing a variable some models don't even use?

## Built from
- [[Log-Likelihood]], [[AICc]], [[Complete-Case Analysis]], [[Missing Value (NA)]].

## The reasoning
1. Log-likelihood sums over rows. More rows, more terms, a different scale.
2. A model on 390 points and one on 376 have incomparable likelihoods.
3. So every model must be fit to the same 376 points.

> [!tip] The insight
> Compare like with like, or the comparison is a trick.

---
*Map:* [[MOC - Molecular Insights]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
