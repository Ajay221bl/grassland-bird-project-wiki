---
title: "Shrinkage"
type: atomic
tags:
  - atomic
  - glms-and-mixed-models
description: "Pulling group estimates toward the overall average, more so for groups with little data."
---

**In plain words:** Shrinkage pulls extreme group estimates toward the average, especially when they are based on little data.

## What it means
An extreme value based on few observations is probably partly luck. Shrinkage discounts that luck, more when there is less data.

## In this project
The property effects saved in PropertyEffects.csv (from the R function `ranef()`) are shrunken estimates.

## Related
- **Read first:** [[Partial Pooling]]
- **Read next:** [[ranef()]], [[Property Variance]]

---
*Map:* [[MOC - GLMs and Mixed Models]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
