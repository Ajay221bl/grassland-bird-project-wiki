---
title: "Join"
type: atomic
tags:
  - atomic
  - wrangling
aliases:
  - "Joins"
  - "Key"
description: "Combining two tables by matching rows on a shared column (the key)."
---

**In plain words:** A join glues two tables together by matching a column they share.

## What it means
Birds are in one file and habitat in another. Both have the point name, `PtNum`. Matching rows on that column brings each point's habitat next to its bird records. Different kinds of join keep different rows: a "left join" keeps every row of the first table; a "semi join" only filters the first table.

## In this project
`left_join()` adds species counts and habitat to the visits; `semi_join()` keeps only the ground records that belong to kept visits.

## Related
- **Read next:** [[left_join()]], [[semi_join()]], [[Data Pipeline]]

---
*Map:* [[MOC - Data Wrangling]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
