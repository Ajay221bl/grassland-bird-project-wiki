---
title: "Dispersion Ratio"
type: atomic
tags:
  - atomic
  - statistics-foundations
aliases:
  - "Variance-to-mean ratio"
  - "Dispersion"
description: "The actual spread divided by the spread the model expects; 1 means a perfect Poisson."
---

**In plain words:** The dispersion ratio checks whether the data are as spread out as a Poisson model expects. About 1 = fine, above 1 = too spread out, below 1 = too tight.

## What it means
For raw data: variance divided by mean. After fitting a model, a similar ratio is calculated from the model's leftovers ([[Pearson Residual|Pearson residuals]]). Above 1 is [[Overdispersion]]; below 1 is [[Underdispersion]].

## In this project
Within properties (raw data): 0.61 to 0.70, except 1.59 at Bald Knob. Best models after fitting: **0.73** (all species) and **0.61** (focal). So your data were tighter than Poisson expects.

## Related
- **Read first:** [[Variance]], [[Poisson Distribution]]
- **Read next:** [[Overdispersion]], [[Underdispersion]], [[check_overdispersion()]]

---
*Map:* [[MOC - Statistics Foundations]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
