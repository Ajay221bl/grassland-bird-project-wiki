---
title: "Tidy Data"
type: atomic
tags:
  - atomic
  - wrangling
description: "Each column one variable, each row one observation, each table one kind of observation."
---

**In one line:** Tidy data: one variable per column, one observation per row.

## From first principles
Software is fast at doing the same thing to every row. That only works if every row is the same kind of thing. Tidy data makes that true. The first question to ask of any table: what is one row?

## In this project
Four units in sequence: [[Detection Record]], [[Point-Visit]], [[Survey Point]], [[Property]]. The last never becomes a table; it enters the model as a grouping.

## The insight
> Before any statistics, decide what a row is. Most analysis errors start there.

## Connections
- **Leads to:** [[Unit of Analysis]], [[Data Pipeline]], [[group_by() and summarize()]]

---
*Map:* [[MOC - Data Wrangling]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
