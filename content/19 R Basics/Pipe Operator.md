---
title: "Pipe Operator"
type: atomic
tags:
  - atomic
  - r-basics
aliases:
  - "Pipe"
description: "Sends the result on the left into the function on the right. Read it as \"then\"."
---

**In plain words:** The pipe `%>%` means "and then". It passes the result of one step into the next.

```r
rawDat %>% filter(GroundCount > 0) %>% group_by(PtNum) %>% summarize(n = n())
```
Read: take the raw data, **then** keep ground records, **then** group by point, **then** count rows per point.

## Related
- **Read first:** [[Function]]
- **Read next:** [[tidyverse]], [[mutate()]], [[group_by() and summarize()]]

---
*Map:* [[MOC - R Language Basics]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
