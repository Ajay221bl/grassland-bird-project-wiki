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
description: "Rescaling a variable so its average is 0 and its standard deviation is 1."
---

**In plain words:** A z-score says how many standard deviations above or below average a value is.

## What it means
Numbers on different scales are hard to compare (percent of trees versus covariance units in the hundreds). To standardize, subtract the average and divide by the standard deviation: z = (value − average) / SD. Now every variable is measured in the same unit: standard deviations.

| Tree cover | z-score |
|:--:|:--:|
| 0% | −1.05 |
| 36.4% (average) | 0 |
| 100% | +1.83 |

## Why it helps
Effects become comparable, the model's starting value (intercept) describes an average point, and the computer fits the model more easily.

## In this project
The habitat measures are standardized in [[ptClean]] (columns ending in `_z`). One SD is 35 percentage points of tree cover, 20 of scrub cover, and 243 units of spatial covariance at the largest window. Wind and sky are not standardized.

## Related
- **Read first:** [[Mean]], [[Standard Deviation]]
- **Read next:** [[Per-SD Effect]], [[scale()]], [[Intercept]]

---
*Map:* [[MOC - Data Wrangling]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
