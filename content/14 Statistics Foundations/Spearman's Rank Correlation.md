---
title: "Spearman's Rank Correlation"
type: atomic
tags:
  - atomic
  - statistics-foundations
aliases:
  - "Spearman's rho"
  - "\u03c1"
  - "rho"
description: "Correlation computed on ranks, robust to skew and outliers."
---

**In one line:** Rank the values, then correlate the ranks.

## From first principles
Replace each value by its rank. Extreme values become just "the lowest", so skewed variables like SpCov3 don't dominate.

## In this project
Collinearity check (HabitatCorrelations_Spearman.csv): scales 0.47 to 0.76; cover vs spatial covariance −0.24 to −0.39; tree vs scrub −0.02. All-species vs focal richness −0.21.

## Connections
- **Builds on:** [[Correlation]], [[Skewness]]
- **Leads to:** [[Collinearity]], [[Q24 Why not all three scales in one model]]

---
*Map:* [[MOC - Statistics Foundations]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
