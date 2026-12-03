---
title: "Double Bracket Indexing"
type: atomic
tags:
  - atomic
  - r-basics
aliases:
  - "Double brackets"
description: "Picks one item by name, even when the name is stored in another object."
---

**In plain words:** `[[ ]]` picks one item out of a list by its name. `fitsRich[["M0_Null"]]` takes the M0 model.

## In this project
`fitsRich[[rownames(selRich)[1]]]` means "take the model whose name is first in the ranking", which is the best model.

## Related
- **Read first:** [[Dollar Operator]]
- **Read next:** [[lapply() and sapply()]]

---
*Map:* [[MOC - R Language Basics]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
