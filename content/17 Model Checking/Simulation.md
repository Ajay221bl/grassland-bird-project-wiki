---
title: "Simulation"
type: atomic
tags:
  - atomic
  - model-checking
aliases:
  - "Simulate"
  - "Simulations"
description: "Generating artificial data from a model to see what it predicts."
---

**In one line:** Let the model make fake data, then compare with the real data.

## From first principles
If you can't calculate what "normal" looks like, simulate it. A model that is right should produce data that look like yours.

```r
rpois(10, 11.3)   # ten simulated richness values
```

## Connections
- **Leads to:** [[Scaled Residual]], [[DHARMa]], [[Random Seed]]

---
*Map:* [[MOC - Model Checking]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
