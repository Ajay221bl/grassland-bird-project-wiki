---
title: "Exponential and e"
type: atomic
tags:
  - atomic
  - statistics-foundations
aliases:
  - "e"
  - "exp"
  - "Exponential"
description: "e is about 2.718; exp(x) means e to the power x, which is always positive and turns adding into multiplying."
---

**In plain words:** `exp()` is the function that turns the model's log-scale numbers back into normal numbers, such as rate ratios.

## What it means
Two useful facts:
- e^(a + b) = eᵃ × eᵇ. Adding on the log scale becomes multiplying on the normal scale. That is why effects in your model multiply.
- e to any power is positive, so predicted counts can never be negative.

## In this project
Rate ratio = exp(effect). exp(−0.0611) = 0.94 (the spatial covariance effect for all species); exp(2.470) = 11.8 (the starting value).

```r
exp(-0.0611)   # 0.941
```

## Related
- **Read next:** [[Logarithm]], [[Rate Ratio]], [[Log Link]]

---
*Map:* [[MOC - Statistics Foundations]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
