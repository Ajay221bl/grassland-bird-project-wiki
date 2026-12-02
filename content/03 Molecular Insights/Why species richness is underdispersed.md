---
title: "Why species richness is underdispersed"
type: molecular
tags:
  - molecular
  - molecular-insights
description: "A sum of yes/no outcomes has a ceiling."
---

## The question
Why is richness less variable than a Poisson count?

## Built from
- [[Species Richness]], [[Probability]], [[Variance]], [[Underdispersion]], [[Poisson Distribution]].

## The reasoning
1. Each species at a point is found (1) or not (0). Each counts at most once.
2. If species i is found with probability pᵢ, mean = Σpᵢ and variance = Σpᵢ(1 − pᵢ).
3. Since (1 − pᵢ) < 1, variance < mean, always.
4. Example: 20 species at p = 0.5: mean 10, variance 5, ratio 0.5.
5. A Poisson assumes ratio 1, so it overstates spread: intervals too wide, results conservative.

```r
p <- rep(0.5, 20); c(mean = sum(p), var = sum(p * (1 - p)))
```

## So in this project
Dispersion 0.73 and 0.61; generalized Poisson confirms about 0.75.

> [!tip] The insight
> When the pool is finite, the count can't run wild. Ceilings squeeze variance.

---
*Map:* [[MOC - Molecular Insights]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
