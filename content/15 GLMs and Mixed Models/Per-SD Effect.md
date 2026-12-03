---
title: "Per-SD Effect"
type: atomic
tags:
  - atomic
  - glms-and-mixed-models
aliases:
  - "Per SD"
  - "Per unit"
description: "An effect given per one standard deviation of a predictor."
---

**In plain words:** "Per SD" means "per one standard deviation", which is one typical step of that predictor in your data.

## What it means
Because the habitat measures were standardized, each effect is for a 1 SD increase. To turn it into real units you need the SD:
- tree cover: 1 SD = 35 percentage points,
- scrub cover: 1 SD = 20 percentage points,
- spatial covariance (810 m window): 1 SD = 243 units.

You can also convert to a smaller step. For focal species and tree cover, per 10 percentage points: exp(−0.4335 × 10 / 34.8) = 0.88, about 12% fewer.

## Watch out
A per-SD effect depends on how spread out your data are. Always give the real units too: "35% fewer per SD, that is, per 35 percentage points of tree cover."

```r
exp(-0.4335 * 10 / 34.8)   # 0.883
```

## Related
- **Read first:** [[Standardization (z-score)]], [[Rate Ratio]]
- **Read next:** [[Q18 Why standardize]]

---
*Map:* [[MOC - GLMs and Mixed Models]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
