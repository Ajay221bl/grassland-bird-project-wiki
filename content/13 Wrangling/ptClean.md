---
title: "ptClean"
type: atomic
tags:
  - atomic
  - wrangling
description: "The final table: one row per survey point. It is the only table the models use."
---

**In plain words:** `ptClean` is the finished table: 376 rows, one per point, with everything the models need.

## What one row holds
The point name, property, year, whether it is roadside, its location, number of visits (always 3), average wind and sky, the habitat values (`SpCov3`, `SpCov9`, `SpCov27`, `Tree50`, `Scrub50`) and their standardized versions (ending in `_z`), and the two responses: `CumRichness` (all species) and `CumFocalRichness` (focal species).

## Why it matters
Everything before this table is preparation; everything after is analysis. A clean, checked final table is what makes the whole project trustworthy and repeatable.

## Related
- **Read first:** [[Data Pipeline]], [[Cumulative Richness]], [[Standardization (z-score)]]
- **Read next:** [[GLMM]], [[Analysis Script Walkthrough]]

---
*Map:* [[MOC - Data Wrangling]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
