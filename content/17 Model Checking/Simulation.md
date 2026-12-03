---
title: "Simulation"
type: atomic
tags:
  - atomic
  - model-checking
aliases:
  - "Simulate"
  - "Simulations"
description: "Making artificial data from a model to see what it predicts."
---

**In plain words:** Simulation means letting the model make fake data, then comparing the fake data with the real data.

## What it means
If you can't calculate what "normal" should look like, simulate it. A correct model should produce fake data that look like your real data.

```r
rpois(10, 11.3)   # ten fake species counts from a Poisson with average 11.3
```

## Related
- **Read next:** [[Scaled Residual]], [[DHARMa]], [[Random Seed]]

---
*Map:* [[MOC - Model Checking]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
