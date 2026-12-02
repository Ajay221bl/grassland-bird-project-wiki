---
title: "Variance"
type: atomic
tags:
  - atomic
  - statistics-foundations
aliases:
  - "s\u00b2"
  - "Var"
description: "The average squared distance from the mean, a measure of spread."
---

**In one line:** Variance measures how spread out the values are.

## From first principles
For each value, find its distance from the mean, square it so negatives don't cancel positives, and average: s² = Σ(xᵢ − x̄)² / (n − 1). Dividing by n − 1 corrects for the mean itself being estimated from the same data.

## In this project
All-species richness variance 12.39 across points; 8.01 at Dark Corner. The ratio to the mean is the [[Dispersion Ratio]].

```r
var(c(9, 12, 13))   # 4.33
```

## Connections
- **Builds on:** [[Mean]]
- **Leads to:** [[Standard Deviation]], [[Dispersion Ratio]], [[Property Variance]]

---
*Map:* [[MOC - Statistics Foundations]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
