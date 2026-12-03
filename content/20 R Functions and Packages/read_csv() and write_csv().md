---
title: "read_csv() and write_csv()"
type: atomic
tags:
  - atomic
  - r-functions-and-packages
aliases:
  - "read_csv"
  - "write_csv"
description: "Read a CSV file into a table; save a table as a CSV file."
---

**In plain words:** `read_csv()` opens a CSV file as a table; `write_csv()` saves a table as a CSV. `read_csv()` also removes stray spaces at the ends of text.

```r
rawDat <- read_csv(here(DataPath, "SSP_AllBirdData_NewPointNums_NAOMIT.csv"))
write_csv(siteSummary, here(ResultsPath, "RichnessBySite_Summary.csv"))
```

## Related
- **Read first:** [[tidyverse]], [[here()]]
- **Read next:** [[Stray Spaces in Codes]], [[Results Tables]]

---
*Map:* [[MOC - R Functions and Packages]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
