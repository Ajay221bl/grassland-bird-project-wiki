---
title: "left_join()"
type: atomic
tags:
  - atomic
  - r-functions-and-packages
aliases:
  - "left_join"
description: "Add matching columns from a second table, keeping every row of the first."
---

**In plain words:** `left_join()` adds information from a second table, keeping every row of the first table even if there is no match.

## In this project
Visits with no ground species have no match in the species-count table, so they get NA, which is then set to 0. That keeps zero-species visits in the data instead of losing them.

## Related
- **Read first:** [[Join]]
- **Read next:** [[replace_na() and coalesce()]], [[semi_join()]]

---
*Map:* [[MOC - R Functions and Packages]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
