---
title: "n(), n_distinct() and first()"
type: atomic
tags:
  - atomic
  - r-functions-and-packages
aliases:
  - "n_distinct"
  - "n()"
  - "first()"
description: "Count rows; count different values; take the first value."
---

**In plain words:** `n()` counts rows, `n_distinct()` counts how many **different** values there are, and `first()` takes the first value in a group.

## In this project
`n_distinct(SpeciesCode)` is the heart of [[Cumulative Richness]]: it counts each species once, however many times it was seen. `first(Wind)` keeps a visit's wind code.

## Related
- **Read first:** [[group_by() and summarize()]]
- **Read next:** [[Cumulative Richness]], [[Membership Operator]]

---
*Map:* [[MOC - R Functions and Packages]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
