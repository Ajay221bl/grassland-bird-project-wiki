---
title: "filter()"
type: atomic
tags:
  - atomic
  - r-functions-and-packages
aliases:
  - "filter"
description: "Keep only the rows that meet a condition."
---

**In plain words:** `filter()` keeps the rows that match a condition and drops the rest.

```r
groundDat <- rawDat %>% filter(GroundCount > 0)   # keep records with a bird on the ground
```

## Related
- **Read first:** [[Logical Operators]]
- **Read next:** [[Ground Count]], [[HO55 Data-Entry Fix]]

---
*Map:* [[MOC - R Functions and Packages]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
