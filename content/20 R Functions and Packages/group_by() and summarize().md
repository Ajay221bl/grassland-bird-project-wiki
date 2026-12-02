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
description: "Collapse each group of rows into one summary row."
---

**In one line:** Split by group, summarize each, stack the results.

```r
groundDat %>% group_by(PtNum, Date, Survey) %>%
  summarize(Richness = n_distinct(SpeciesCode), .groups = "drop")
```

## In this project
Visits, richness per visit, richness per point, and one row per point all come from this pattern. Grouping by columns constant within a point keeps them in the output.

## Connections
- **Builds on:** [[Pipe Operator]], [[Tidy Data]]
- **Leads to:** [[n(), n_distinct() and first()]], [[Cumulative Richness]]

---
*Map:* [[MOC - R Functions and Packages]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
