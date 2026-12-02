---
title: "Complete-Case Analysis"
type: atomic
tags:
  - atomic
  - wrangling
aliases:
  - "Complete cases"
description: "Using only rows with no missing values in the variables analyzed."
---

**In one line:** Keep only the rows where everything is known.

## From first principles
Models can't use missing inputs. The simplest fix is to drop incomplete rows. It is honest but has a cost: fewer rows, and bias if the dropped rows differ systematically.

## In this project
40 points dropped (39 flood-masked, HB51 and HB72 for land cover; HB72 lacked both). 376 remain: BK lost 2, CR 12, DC 0, HB 22, HO 4. Dropping even for a variable a model doesn't use keeps every model on the same rows.

## Connections
- **Builds on:** [[Missing Value (NA)]]
- **Leads to:** [[Why every model must use the same rows]], [[Q08 Why drop 40 points]]

---
*Map:* [[MOC - Data Wrangling]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
