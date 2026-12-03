---
title: "Missing Value (NA)"
type: atomic
tags:
  - atomic
  - wrangling
aliases:
  - "NA"
  - "Missing values"
  - "Missing data"
description: "A blank where a value should be; R writes it as NA."
---

**In plain words:** NA means "not available": the value is unknown.

## What it means
A missing value is not zero. Zero is a known amount; NA is unknown. R spreads the unknown: 3 + NA gives NA. So for each case you must decide whether NA really means zero (no birds in that band) or truly unknown (habitat not measured).

## In this project
- Missing distance-band counts: treated as 0.
- A visit with no ground species: its species count is set to 0.
- Missing habitat: the point is dropped.

Even though the file name says "NAOMIT" (NAs removed), `Dist_50` was missing once and `FlyOver` five times.

## Related
- **Read next:** [[Complete-Case Analysis]], [[replace_na() and coalesce()]], [[Flood Masking]]

---
*Map:* [[MOC - Data Wrangling]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
