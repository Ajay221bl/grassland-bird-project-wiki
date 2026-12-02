---
title: "Logical Operators"
type: atomic
tags:
  - atomic
  - r-basics
aliases:
  - "NOT"
  - "AND"
description: "`!` means NOT, `&` means AND."
---

**In one line:** Combine TRUE/FALSE conditions.

```r
filter(!(PtNum == "HO55" & Survey == "3" & Date == "6/20/2022"))
```
removes exactly the one row matching all three.

## Connections
- **Builds on:** [[Comparison Operators]]
- **Leads to:** [[filter()]], [[HO55 Data-Entry Fix]]

---
*Map:* [[MOC - R Language Basics]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
