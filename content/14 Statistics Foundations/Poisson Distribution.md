---
title: "Poisson Distribution"
type: atomic
tags:
  - atomic
  - statistics-foundations
aliases:
  - "Poisson"
description: "The basic count distribution; one parameter \u03bb is both its mean and its variance."
---

**In one line:** Poisson: counts of independent events at a steady rate, with variance equal to the mean.

## From first principles
P(Y = k) = λᵏ e^−λ / k!. One number, λ, sets the center and the spread. Small λ piles up near zero; bigger λ is wider and more symmetric.

![[fig_poisson.png]]

## In this project
With λ = 11.3, the most likely value is 11 (probability 0.12); 5 or fewer has probability 0.03.

```r
dpois(11, 11.3)        # 0.118
ppois(5, 11.3)         # 0.03
```

## The insight
> One parameter for center and spread is elegant and strict. Check whether your data obey it.

## Connections
- **Builds on:** [[Count Data]], [[Factorial]], [[Exponential and e]]
- **Leads to:** [[Lambda (Expected Count)]], [[Dispersion Ratio]], [[Generalized Linear Model]]

---
*Map:* [[MOC - Statistics Foundations]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
