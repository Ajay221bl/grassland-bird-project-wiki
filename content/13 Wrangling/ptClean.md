---
title: "ptClean"
type: atomic
tags:
  - atomic
  - wrangling
description: "The final table: one row per survey point, the only table the models use."
---

**In one line:** ptClean is the project distilled into 376 rows.

## What a row holds
Point, property, year, roadside, coordinates, number of visits (3), mean wind and sky, raw habitat (`SpCov3`, `SpCov9`, `SpCov27`, `Tree50`, `Scrub50`), their z-scores (`_z`), `CumRichness` and `CumFocalRichness`.

## From first principles
Everything before this table is preparation. Everything after is inference. A clean, checked final table is the hinge of a reproducible analysis.

## Connections
- **Builds on:** [[Data Pipeline]], [[Cumulative Richness]], [[Standardization (z-score)]]
- **Leads to:** [[GLMM]], [[Analysis Script Walkthrough]]

---
*Map:* [[MOC - Data Wrangling]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
