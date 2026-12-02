---
title: "Join"
type: atomic
tags:
  - atomic
  - wrangling
aliases:
  - "Joins"
  - "Key"
description: "Combining two tables by matching a shared column, the key."
---

**In one line:** A join glues two tables together where their keys match.

## From first principles
Birds are in one file, habitat in another. Both have `PtNum`. Matching rows by that key brings habitat to each bird record. Different joins keep different rows: a left join keeps everything on the left; a semi join only filters.

## In this project
`left_join()` adds richness to visits and habitat to visits; `semi_join()` keeps ground records that belong to kept visits.

## Connections
- **Leads to:** [[left_join()]], [[semi_join()]], [[Data Pipeline]]

---
*Map:* [[MOC - Data Wrangling]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
