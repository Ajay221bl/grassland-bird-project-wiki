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
description: "A blank where a value should be; R writes it NA."
---

**In one line:** NA means "I don't know".

## From first principles
A missing value is not zero. Zero is a known amount; NA is an unknown one. R propagates the unknown: 3 + NA is NA. You must decide, case by case, whether NA means "zero" (no birds in a band) or "truly unknown" (habitat not measured).

## In this project
Band counts: NA treated as 0. Visit richness with no ground species: NA turned to 0. Habitat NA: the point is dropped. Despite "NAOMIT" in the file name, `Dist_50` had 1 NA and `FlyOver` 5.

## Connections
- **Leads to:** [[Complete-Case Analysis]], [[replace_na() and coalesce()]], [[Flood Masking]]

---
*Map:* [[MOC - Data Wrangling]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
