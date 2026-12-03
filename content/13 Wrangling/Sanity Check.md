---
title: "Sanity Check"
type: atomic
tags:
  - atomic
  - wrangling
aliases:
  - "Sanity checks"
description: "A quick printed check that a step gave the expected numbers."
---

**In plain words:** A sanity check prints counts after a step so you can see that nothing went wrong.

## What it means
Code usually fails quietly. A join can accidentally duplicate rows; a filter can drop too many. Printing the number of rows and other totals after each step makes those quiet errors visible.

## In this project
The console should show 1,250 visits at 416 points, then 1,130 visits at 376 points, "3: 376" (every point has three visits), and 376 rows with no missing values in [[ptClean]].

## Related
- **Read next:** [[Reproducibility]], [[table()]], [[Data Pipeline]]

---
*Map:* [[MOC - Data Wrangling]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
