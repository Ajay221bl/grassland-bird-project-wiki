---
title: "read_csv() and write_csv()"
type: atomic
tags:
  - atomic
  - r-functions-and-packages
aliases:
  - "read_csv"
  - "write_csv"
description: "Read a CSV into a tibble; save a tibble as CSV. read_csv trims spaces at ends by default."
---

**In one line:** CSV in, CSV out.

```r
rawDat <- read_csv(here(DataPath, "SSP_AllBirdData_NewPointNums_NAOMIT.csv"))
write_csv(siteSummary, here(ResultsPath, "RichnessBySite_Summary.csv"))
```

## Connections
- **Builds on:** [[tidyverse]], [[here()]]
- **Leads to:** [[Stray Spaces in Codes]], [[Results Tables]]

---
*Map:* [[MOC - R Functions and Packages]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
