---
title: "Evidence Ratio"
type: atomic
tags:
  - atomic
  - model-selection
description: "The ratio of two models' Akaike weights, exp(\u0394\u0394/2)."
---

**In one line:** How many times better supported one model is than another.

## In this project
M3c vs M3b: exp(8.389/2) = 66. Focal M3a vs M1: exp(1.778/2) = 2.4. Best habitat vs M0: millions.

```r
exp(8.389 / 2)   # 66.4
```

## Connections
- **Builds on:** [[Akaike Weight]]
- **Leads to:** [[Two-Unit Rule]]

---
*Map:* [[MOC - Model Selection]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
