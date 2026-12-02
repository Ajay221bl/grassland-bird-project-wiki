---
title: "Model Formula"
type: atomic
tags:
  - atomic
  - r-basics
aliases:
  - "Formula"
description: "\"Response ~ predictors\": the model's structure written as text."
---

**In one line:** `y ~ x` means y explained by x.

```r
CumRichness ~ Tree50_z + Scrub50_z + WindMean + SkyMean + (1|Site)
```

## Watch out
`~` has three meanings: "explained by" in a formula, "a function of .x" inside `across()`, and "is distributed as" in math. Context decides.

## Connections
- **Builds on:** [[Response Variable]], [[Covariate]]
- **Leads to:** [[paste() and as.formula()]], [[Random Intercept]]

---
*Map:* [[MOC - R Language Basics]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
