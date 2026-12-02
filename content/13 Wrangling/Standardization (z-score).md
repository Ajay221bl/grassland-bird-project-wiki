---
title: "Standardization (z-score)"
type: atomic
tags:
  - atomic
  - wrangling
aliases:
  - "z-score"
  - "Standardize"
  - "Standardized"
  - "_z"
description: "Rescaling a variable to mean 0 and SD 1: z = (x \u2212 mean) / SD."
---

**In one line:** A z-score says how many standard deviations above or below average a value is.

## From first principles
Numbers on different scales can't be compared. Subtract the mean (center) and divide by the SD (scale). Now every variable is in the same unit: standard deviations.

| Tree cover | z-score |
|:--:|:--:|
| 0% | −1.05 |
| 36.4% | 0 |
| 100% | +1.83 |

## Why it helps
Comparable effects, an intercept that means "average point", and easier fitting.

## In this project
Done twice: in `datClean` (per visit, for checks) and in [[ptClean]] (per point, used in models). Wind and sky not standardized.

## Connections
- **Builds on:** [[Mean]], [[Standard Deviation]]
- **Leads to:** [[Per-SD Effect]], [[scale()]], [[Intercept]]

---
*Map:* [[MOC - Data Wrangling]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
