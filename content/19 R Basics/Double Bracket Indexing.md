---
title: "Double Bracket Indexing"
type: atomic
tags:
  - atomic
  - r-basics
aliases:
  - "Double brackets"
description: "Takes one element by name, including a name stored in another object."
---

**In one line:** `fitsRich[["M0_Null"]]` pulls one model from a list.

## In this project
`fitsRich[[rownames(selRich)[1]]]` takes the best model by name. `ptClean[[v]]` takes the column whose name is stored in `v`.

## Connections
- **Builds on:** [[Dollar Operator]]
- **Leads to:** [[lapply() and sapply()]]

---
*Map:* [[MOC - R Language Basics]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
