---
title: "Poisson Distribution"
type: atomic
tags:
  - atomic
  - statistics-foundations
aliases:
  - "Poisson"
description: "The standard distribution for counts; one number, \u03bb, is both its average and its variance."
---

**In plain words:** The Poisson distribution describes how counts scatter around their average. It assumes the spread (variance) equals the average.

## What it means
One number, λ ("lambda", the expected count), sets both where the counts center and how spread out they are. With a small λ, counts pile up near zero; with a bigger λ, the shape is wider and more symmetric.

![[fig_poisson.png]]

For the curious: the chance of seeing exactly k is λᵏ e^−λ / k!.

## In this project
With an expected count of 11.3 species, the most likely single value is 11 (about a 12% chance), and seeing 5 or fewer has only about a 3% chance. Your data turned out to be a bit less spread out than Poisson assumes (see [[Underdispersion]]).

```r
dpois(11, 11.3)        # 0.118
ppois(5, 11.3)         # 0.03
```

## Related
- **Read first:** [[Count Data]], [[Factorial]], [[Exponential and e]]
- **Read next:** [[Lambda (Expected Count)]], [[Dispersion Ratio]], [[Generalized Linear Model]]

---
*Map:* [[MOC - Statistics Foundations]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
