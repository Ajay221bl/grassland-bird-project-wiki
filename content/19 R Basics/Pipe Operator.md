---
title: "Pipe Operator"
type: atomic
tags:
  - atomic
  - r-basics
aliases:
  - "Pipe"
description: "Passes the result on the left into the function on the right. Read it as \"then\"."
---

**In one line:** `a %>% f()` means "take a, then do f".

```r
rawDat %>% filter(GroundCount > 0) %>% group_by(PtNum) %>% summarize(n = n())
```

## Connections
- **Builds on:** [[Function]]
- **Leads to:** [[tidyverse]], [[mutate()]], [[group_by() and summarize()]]

---
*Map:* [[MOC - R Language Basics]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
