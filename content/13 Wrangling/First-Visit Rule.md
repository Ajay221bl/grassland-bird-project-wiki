---
title: "First-Visit Rule"
type: atomic
tags:
  - atomic
  - wrangling
description: "Keep the earliest visit of each survey round, so every point has exactly three visits."
---

**In plain words:** If a point has two visits in the same round, keep the first one.

## What it means
One general rule that handles every case is better than fixing each problem by hand. Sort the visits by date and keep the first visit for each point and round. Any accidental extra visit disappears.

## In this project
In R: `arrange(PtNum, Date) %>% distinct(PtNum, Survey, .keep_all = TRUE)`. For DC67 it keeps June 7 and drops June 8. Afterwards every point has exactly three visits (the check prints "3: 376").

## Related
- **Read first:** [[Survey Round]]
- **Read next:** [[DC67 Extra Visit]], [[HO55 Data-Entry Fix]], [[distinct()]]

---
*Map:* [[MOC - Data Wrangling]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
