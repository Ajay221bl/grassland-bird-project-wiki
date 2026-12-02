---
title: "distinct()"
type: atomic
tags:
  - atomic
  - r-functions-and-packages
aliases:
  - "distinct"
description: "Keep only the first row for each unique combination of named columns."
---

**In one line:** Remove duplicates, keep the first.

```r
ptVisits <- datClean %>% arrange(PtNum, Date) %>%
  distinct(PtNum, Survey, .keep_all = TRUE)
```

## Connections
- **Builds on:** [[arrange()]]
- **Leads to:** [[First-Visit Rule]]

---
*Map:* [[MOC - R Functions and Packages]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
