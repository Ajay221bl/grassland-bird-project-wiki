---
title: "Covariance"
type: atomic
tags:
  - atomic
  - habitat-measurement
aliases:
  - "Cov"
description: "Whether two quantities rise and fall together: positive if they do, negative if one rises as the other falls."
---

**In one line:** Covariance asks: when one goes up, does the other?

## From first principles
Take pairs of values, like tree cover and grass cover in each pixel. For each pair, ask: is tree above its average, and is grass above its average? Multiply the two deviations. Same side gives a positive product; opposite sides give a negative one. Average the products. That is covariance.

Cov(T, G) = (1/n) × Σ (Tᵢ − T̄)(Gᵢ − Ḡ)

If one variable never varies, every product is zero, so covariance is zero.

## In this project
Computed among the pixels of each window to give [[Spatial Covariance]]. Units are percent × percent, which is why the numbers are large.

## The insight
> Covariance is agreement, measured. Its sign tells direction. Its size depends on units, which is why we standardize.

## Connections
- **Builds on:** [[Mean]], [[Variance]]
- **Leads to:** [[Spatial Covariance]], [[Correlation]], [[Variance-Covariance Matrix]]

---
*Map:* [[MOC - Measuring Habitat]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
