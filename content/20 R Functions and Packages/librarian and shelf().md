---
title: "librarian and shelf()"
type: atomic
tags:
  - atomic
  - r-functions-and-packages
aliases:
  - "librarian"
  - "shelf"
description: "Installs packages if needed and loads them, in one line."
---

**In plain words:** `shelf()` (from the librarian package) loads all the packages in one line and installs any that are missing.

```r
shelf(tidyverse, lme4, MuMIn, performance, DHARMa, glmmTMB, here, lib = tempdir(), quiet = TRUE)
```

## Related
- **Read first:** [[Package]]
- **Read next:** [[Reproducibility]], [[Session Info]]

---
*Map:* [[MOC - R Functions and Packages]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
