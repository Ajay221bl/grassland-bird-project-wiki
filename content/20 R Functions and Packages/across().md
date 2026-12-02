---
title: "across()"
type: atomic
tags:
  - atomic
  - r-functions-and-packages
aliases:
  - "across"
description: "Apply the same function to several columns."
---

**In one line:** Do it to many columns at once.

```r
mutate(across(c(SpCov3, SpCov9, SpCov27, Tree50, Scrub50),
              ~ as.numeric(scale(.x)), .names = "{.col}_z"))
```

## Connections
- **Builds on:** [[mutate()]]
- **Leads to:** [[scale()]], [[Standardization (z-score)]]

---
*Map:* [[MOC - R Functions and Packages]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
