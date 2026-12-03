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

**In plain words:** `mutate()` adds a new column or changes an existing one.

```r
rawDat <- rawDat %>% mutate(SpeciesCode = str_trim(SpeciesCode),          # remove stray spaces
                            Site = str_extract(PtNum, "^[A-Za-z]+"))    # property code from point name
```

## Related
- **Read first:** [[Pipe Operator]]
- **Read next:** [[across()]], [[str_trim() and str_extract()]]

---
*Map:* [[MOC - R Functions and Packages]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
