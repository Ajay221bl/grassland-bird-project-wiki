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
description: "A correlation calculated on ranks, so a few extreme values don't dominate."
---

**In plain words:** Spearman's correlation ranks the values first (1st, 2nd, 3rd...) and then correlates the ranks.

## What it means
Replacing values with their ranks means an extreme value becomes just "the lowest", so lopsided variables don't dominate the result.

## In this project
Used to check whether predictors overlap too much (file HabitatCorrelations_Spearman.csv):
- the three window sizes: 0.47 to 0.76 (too related to share a model),
- cover versus spatial covariance: −0.24 to −0.39 (fine together),
- tree versus scrub: −0.02 (unrelated).

All-species versus focal richness across points: −0.21.

## Related
- **Read first:** [[Correlation]], [[Skewness]]
- **Read next:** [[Collinearity]], [[Q24 Why not all three scales in one model]]

---
*Map:* [[MOC - Statistics Foundations]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
