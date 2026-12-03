---
title: "Tidy Data"
type: atomic
tags:
  - atomic
  - wrangling
description: "A table where each column is one variable and each row is one observation."
---

**In plain words:** Tidy data means a neat table: each column holds one kind of information and each row is one thing.

## What it means
Computers are fast at doing the same thing to every row, but only if every row is the same kind of thing. So the first question to ask about any table is: **what does one row stand for?**

## In this project
Your data go through four kinds of row, from small to big: one bird record ([[Detection Record]]), one visit ([[Point-Visit]]), one point ([[Survey Point]]), and finally one property ([[Property]]). The property level never becomes its own table; it goes into the model as the property baseline.

## Related
- **Read next:** [[Unit of Analysis]], [[Data Pipeline]], [[group_by() and summarize()]]

---
*Map:* [[MOC - Data Wrangling]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
