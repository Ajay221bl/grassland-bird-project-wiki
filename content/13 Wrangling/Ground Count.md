---
title: "Ground Count"
type: atomic
tags:
  - atomic
  - wrangling
aliases:
  - "GroundCount"
  - "Ground rule"
description: "The total of a species' counts in the three distance bands; if it is above zero, the species counts."
---

**In plain words:** A species counts at a visit only if at least one bird was on the ground (in a distance band), not just flying over.

## What it means
Add up the three [[Distance Band|distance bands]]. If the total is 1 or more, the bird was using the habitat around the point. A missing band value is treated as 0 (with the R function `coalesce()`), because in R anything plus a missing value is missing.

## In this project
This rule removed 119 fly-over-only records and kept 90 records that had birds both on the ground and overhead. The shortcut "delete every row with a fly-over" would have been wrong, because it would have thrown away those 90.

## Related
- **Read first:** [[Distance Band]], [[Fly-over]]
- **Read next:** [[replace_na() and coalesce()]], [[filter()]]

---
*Map:* [[MOC - Data Wrangling]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
