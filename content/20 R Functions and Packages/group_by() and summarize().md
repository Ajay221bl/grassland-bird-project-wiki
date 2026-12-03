---
title: "group_by() and summarize()"
type: atomic
tags:
  - atomic
  - r-functions-and-packages
aliases:
  - "group_by"
  - "summarize"
  - "summarise"
description: "Split rows into groups and make one summary row per group."
---

**In plain words:** `group_by()` sorts rows into groups; `summarize()` then makes one summary row for each group.

```r
groundDat %>% group_by(PtNum, Date, Survey) %>%
  summarize(Richness = n_distinct(SpeciesCode), .groups = "drop")
```
Read: for each visit (point + date + round), count the different species.

## In this project
This pattern makes the visit table, species per visit, species per point, and the final one-row-per-point table.

## Related
- **Read first:** [[Pipe Operator]], [[Tidy Data]]
- **Read next:** [[n(), n_distinct() and first()]], [[Cumulative Richness]]

---
*Map:* [[MOC - R Functions and Packages]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
