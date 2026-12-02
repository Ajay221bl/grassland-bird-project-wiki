---
title: "mutate()"
type: atomic
tags:
  - atomic
  - r-functions-and-packages
aliases:
  - "mutate"
description: "Add new columns or change existing ones."
---

**In one line:** mutate makes or changes columns.

```r
rawDat <- rawDat %>% mutate(SpeciesCode = str_trim(SpeciesCode),
                            Site = str_extract(PtNum, "^[A-Za-z]+"))
```

## Connections
- **Builds on:** [[Pipe Operator]]
- **Leads to:** [[across()]], [[str_trim() and str_extract()]]

---
*Map:* [[MOC - R Functions and Packages]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
