---
title: "Independence"
type: atomic
tags:
  - atomic
  - wrangling
aliases:
  - "Independent"
  - "Independence assumption"
description: "Two observations are independent if knowing one tells you nothing extra about the other."
---

**In plain words:** Independent data points each bring brand-new information.

## What it means
Statistics assumes each data point is fresh evidence. If two data points share a cause, the second one partly repeats the first. Treating them as independent makes you think you know more than you do, and your uncertainty ranges come out too narrow.

## In this project
Three sources of non-independence, and three responses:
- Visits to a point share habitat and birds → combine the visits into one row.
- Points on a property share management, year, dates and observers → give each property its own baseline ([[Random Intercept]]).
- Nearby points share landscape → check with [[Spatial Autocorrelation]].

## Related
- **Read next:** [[Pseudoreplication]], [[Sampling Unit]], [[Spatial Autocorrelation]]

---
*Map:* [[MOC - Data Wrangling]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
