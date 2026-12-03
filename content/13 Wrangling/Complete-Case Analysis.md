---
title: "Complete-Case Analysis"
type: atomic
tags:
  - atomic
  - wrangling
aliases:
  - "Complete cases"
description: "Using only the rows that have no missing values."
---

**In plain words:** Complete-case analysis means keeping only the rows where every value is known.

## What it means
Models cannot use missing values. The simplest fix is to drop the incomplete rows. It is honest, but it has costs: fewer rows, and possible bias if the dropped rows are different in some way.

## In this project
40 points were dropped (39 because of flooding in the satellite images, plus HB51 and HB72 for missing land cover; HB72 was missing both). 376 remain. Dropped per property: Bald Knob 2, Camp Robinson 12, Dark Corner 0, Holla Bend 22, Howell 4. A point missing any habitat value is dropped from all models, so every model uses exactly the same points.

## Related
- **Read first:** [[Missing Value (NA)]]
- **Read next:** [[Why every model must use the same rows]], [[Q08 Why drop 40 points]]

---
*Map:* [[MOC - Data Wrangling]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
