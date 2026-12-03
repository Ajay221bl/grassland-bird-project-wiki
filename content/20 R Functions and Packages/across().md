---
title: "across()"
type: atomic
tags:
  - atomic
  - r-functions-and-packages
aliases:
  - "across"
description: "Apply the same change to several columns at once."
---

**In plain words:** `across()` does the same thing to several columns at once.

```r
mutate(across(c(SpCov3, SpCov9, SpCov27, Tree50, Scrub50),
              ~ as.numeric(scale(.x)), .names = "{.col}_z"))
```
Read: standardize each of these five habitat columns and save the result in a new column ending in `_z`.

## Related
- **Read first:** [[mutate()]]
- **Read next:** [[scale()]], [[Standardization (z-score)]]

---
*Map:* [[MOC - R Functions and Packages]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
