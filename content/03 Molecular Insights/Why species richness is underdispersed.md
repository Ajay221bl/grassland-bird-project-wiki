---
title: "Why species richness is underdispersed"
type: molecular
tags:
  - molecular
  - molecular-insights
description: "A species can only be counted once, so the count can't spread out as much as Poisson expects."
---

**Short answer:** Each species is counted at most once, and there is a limited list of species that could show up. That caps how much the count can vary, so it varies less than a Poisson model expects. This is called [[Underdispersion]].

## Step by step
1. At a point, each species is either found (counted as 1) or not (0). See [[Species Richness]].
2. Poisson expects the spread ([[Variance]]) to equal the average. See [[Poisson Distribution]].
3. With yes/no outcomes, the spread is always smaller than the average.
4. Example: 20 possible species, each found half the time ([[Probability]] 0.5). Average 10 species, spread 5. Ratio 0.5, well below Poisson's 1.
5. So Poisson overstates the spread. The error bars come out wider than they need to be, which makes the results **cautious**, not overconfident.

```r
p <- rep(0.5, 20); c(mean = sum(p), var = sum(p * (1 - p)))   # mean 10, variance 5
```

## In this project
Dispersion ratios were 0.73 (all species) and 0.61 (focal species). A generalized Poisson model, which allows less spread, gave about 0.75 and the same rankings.

## If someone asks
"The counts vary less than Poisson expects, because each species can only count once. That makes my error bars a bit too wide, so the results are on the cautious side."

---
*Map:* [[MOC - Molecular Insights]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
