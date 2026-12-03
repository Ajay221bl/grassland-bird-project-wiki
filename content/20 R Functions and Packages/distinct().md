---
title: "distinct()"
type: atomic
tags:
  - atomic
  - r-functions-and-packages
aliases:
  - "distinct"
description: "Keep only the first row for each unique combination of chosen columns."
---

**In plain words:** `distinct()` removes duplicates, keeping the first one.

```r
ptVisits <- datClean %>% arrange(PtNum, Date) %>%
  distinct(PtNum, Survey, .keep_all = TRUE)   # first visit of each round at each point
```

## Related
- **Read first:** [[arrange()]]
- **Read next:** [[First-Visit Rule]]

---
*Map:* [[MOC - R Functions and Packages]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
