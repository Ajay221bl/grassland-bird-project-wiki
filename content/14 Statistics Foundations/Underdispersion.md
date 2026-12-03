---
title: "Underdispersion"
type: atomic
tags:
  - atomic
  - statistics-foundations
aliases:
  - "Underdispersed"
description: "Counts that are less spread out than a Poisson model expects."
---

**In plain words:** Underdispersion means the counts are more even, less spread out, than a Poisson model expects.

## What it means
Species richness is a sum of yes/no outcomes: each species is either found or not, and each counts at most once. That kind of sum always has a variance smaller than its average. Example: 20 species, each found half the time, gives an average of 10 but a variance of only 5.

What it does to a Poisson model: it makes the model **too cautious**. Its uncertainty ranges are wider than they should be, so clear effects are if anything even clearer ([[Conservative Inference]]).

![[fig_underdispersion.png]]

## In this project
Dispersion ratios 0.73 and 0.61. A generalized Poisson model estimated the variance at about three quarters of the mean (0.74 and 0.78) and gave the same model rankings.

## Related
- **Read first:** [[Dispersion Ratio]]
- **Read next:** [[Why species richness is underdispersed]], [[Generalized Poisson Distribution]], [[Conservative Inference]]

---
*Map:* [[MOC - Statistics Foundations]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
