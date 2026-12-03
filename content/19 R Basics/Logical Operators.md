---
title: "Logical Operators"
type: atomic
tags:
  - atomic
  - r-basics
aliases:
  - "NOT"
  - "AND"
description: "! means NOT and & means AND."
---

**In plain words:** `!` means "not" and `&` means "and". They combine TRUE/FALSE conditions.

```r
filter(!(PtNum == "HO55" & Survey == "3" & Date == "6/20/2022"))
```
This keeps every row **except** the one that is HO55 **and** round 3 **and** June 20, 2022: the bad record.

## Related
- **Read first:** [[Comparison Operators]]
- **Read next:** [[filter()]], [[HO55 Data-Entry Fix]]

---
*Map:* [[MOC - R Language Basics]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
