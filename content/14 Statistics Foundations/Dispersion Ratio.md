---
title: "Dispersion Ratio"
type: atomic
tags:
  - atomic
  - statistics-foundations
aliases:
  - "Variance-to-mean ratio"
  - "Dispersion"
description: "Observed spread divided by the spread the model expects; 1 for a perfect Poisson."
---

**In one line:** Is the spread what a Poisson promises?

## From first principles
Raw data: variance ÷ mean. After fitting: sum of squared [[Pearson Residual|Pearson residuals]] ÷ residual degrees of freedom. 1 means Poisson-like; above 1, [[Overdispersion]]; below 1, [[Underdispersion]].

## In this project
Within properties (raw): 0.61 to 0.70, but 1.59 at Bald Knob. Best models after fitting: 0.73 (all species) and 0.61 (focal), p < 0.001.

## Connections
- **Builds on:** [[Variance]], [[Poisson Distribution]]
- **Leads to:** [[Overdispersion]], [[Underdispersion]], [[check_overdispersion()]]

---
*Map:* [[MOC - Statistics Foundations]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
