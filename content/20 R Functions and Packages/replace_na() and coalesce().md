---
title: "replace_na() and coalesce()"
type: atomic
tags:
  - atomic
  - r-functions-and-packages
aliases:
  - "replace_na"
  - "coalesce"
description: "Replace missing values with a chosen value."
---

**In plain words:** These functions turn NA (missing) into a value you choose, such as 0.

```r
coalesce(Dist_50, 0) + coalesce(Dist_100, 0) + coalesce(Dist_400, 0)   # missing band = 0
```

## Related
- **Read first:** [[Missing Value (NA)]]
- **Read next:** [[Ground Count]], [[left_join()]]

---
*Map:* [[MOC - R Functions and Packages]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
