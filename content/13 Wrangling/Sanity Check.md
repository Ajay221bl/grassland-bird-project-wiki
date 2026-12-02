---
title: "Sanity Check"
type: atomic
tags:
  - atomic
  - wrangling
aliases:
  - "Sanity checks"
description: "A quick printed check that a step produced the expected numbers."
---

**In one line:** Check the counts after every step, out loud.

## From first principles
Code fails silently more often than loudly. A join can duplicate rows; a filter can drop too many. Printing row counts and expected totals turns silent errors into visible ones.

## In this project
The console should show 1,250 visits at 416 points, 1,130 visits at 376 points, "3: 376" from the visit table, and 376 rows with no NAs in [[ptClean]].

## Connections
- **Leads to:** [[Reproducibility]], [[table()]], [[Data Pipeline]]

---
*Map:* [[MOC - Data Wrangling]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
