---
title: "Variance"
type: atomic
tags:
  - atomic
  - statistics-foundations
aliases:
  - "s\u00b2"
  - "Var"
description: "A measure of how spread out values are: the average squared distance from the mean."
---

**In plain words:** Variance measures how spread out the values are. Bigger variance = more spread.

## What it means
For each value, find how far it is from the mean, square that distance (so negatives don't cancel positives), and average. (Technically you divide by n − 1 instead of n, a small correction.)

Example: 9, 12, 13 have mean 11.33 and variance 4.33.

## In this project
All-species richness had a variance of 12.39 across points; 8.01 at Dark Corner. Comparing variance with the mean gives the [[Dispersion Ratio]], an important model check.

```r
var(c(9, 12, 13))   # 4.33
```

## Related
- **Read first:** [[Mean]]
- **Read next:** [[Standard Deviation]], [[Dispersion Ratio]], [[Property Variance]]

---
*Map:* [[MOC - Statistics Foundations]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
