---
title: "Shrinkage"
type: atomic
tags:
  - atomic
  - glms-and-mixed-models
description: "The pulling of group estimates toward the overall average in partial pooling."
---

**In one line:** Shrinkage tames extreme group estimates that rest on little data.

## From first principles
An extreme value from few observations is likely part luck. Shrinkage discounts luck in proportion to how little data there is.

## In this project
Property rate ratios from `ranef()`, saved in PropertyEffects.csv, are shrunken predictions.

## Connections
- **Builds on:** [[Partial Pooling]]
- **Leads to:** [[ranef()]], [[Property Variance]]

---
*Map:* [[MOC - GLMs and Mixed Models]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
