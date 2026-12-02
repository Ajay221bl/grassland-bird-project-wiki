---
title: "Per-SD Effect"
type: atomic
tags:
  - atomic
  - glms-and-mixed-models
aliases:
  - "Per SD"
  - "Per unit"
description: "An effect expressed per standard deviation of a standardized predictor."
---

**In one line:** "Per SD" means per one typical spread of that variable in this data set.

## From first principles
To get the effect per original unit, divide β by the SD before exponentiating. Focal tree cover: β = −0.4335 per SD (34.8 points). Per 10 points: exp(−0.4335 × 10 / 34.8) = 0.88, about 12% fewer.

## Watch out
Per-SD effects depend on the data's spread. Always give both: "35% fewer per SD, that is per 35 percentage points".

```r
exp(-0.4335 * 10 / 34.8)   # 0.883
```

## Connections
- **Builds on:** [[Standardization (z-score)]], [[Rate Ratio]]
- **Leads to:** [[Q18 Why standardize]]

---
*Map:* [[MOC - GLMs and Mixed Models]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
