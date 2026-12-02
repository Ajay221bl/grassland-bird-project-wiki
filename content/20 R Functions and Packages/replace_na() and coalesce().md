---
title: "replace_na() and coalesce()"
type: atomic
tags:
  - atomic
  - r-functions-and-packages
aliases:
  - "replace_na"
  - "coalesce"
description: "Replace missing values."
---

**In one line:** Turn NA into a value you choose.

```r
coalesce(Dist_50, 0) + coalesce(Dist_100, 0) + coalesce(Dist_400, 0)
```

## Connections
- **Builds on:** [[Missing Value (NA)]]
- **Leads to:** [[Ground Count]], [[left_join()]]

---
*Map:* [[MOC - R Functions and Packages]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
