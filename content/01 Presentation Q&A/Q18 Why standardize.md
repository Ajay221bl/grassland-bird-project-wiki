---
title: "Why did you standardize the habitat covariates? What does \"per SD\" mean?"
type: question
tags:
  - question
  - presentation-q-a
description: "z-scores and comparable effects."
---

## Say this
> The covariates live on very different scales: tree cover from 0 to 100 percent, spatial covariance from about −1,200 to +185. Turning each into a z-score, how many standard deviations above or below average, makes their effects directly comparable, makes the intercept describe an average point, and helps the fitting algorithm. "Per SD" means per one standard deviation across my 376 points.

## The actual SDs
Spatial covariance: 243 units at 65.61 ha, 132 at 0.81 ha. Tree cover: 35 percentage points. Scrub cover: 20 percentage points. Wind and sky were not standardized; their effects are per one step of the mean code.

## If they push
- A per-SD effect depends on the spread in this data set. I give both: "35% fewer focal species per SD, that is per 35 percentage points of tree cover; about 12% per 10 points."

## The chain underneath
[[Mean]] · [[Standard Deviation]] · [[Standardization (z-score)]] · [[Per-SD Effect]] · [[Intercept]].

Related: [[Q17 How do you read a rate ratio]]

---
*Map:* [[MOC - Presentation Q&A]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
