---
title: "Limitations"
type: project
tags:
  - project
  - project
aliases:
  - "Limitations table"
description: "Every limitation, what it could do, and how it was or could be handled."
---

| Limitation | What it could do to the results | What was done, or the fix |
|:--|:--|:--|
| [[Imperfect Detection]] | Detection differences could look like habitat effects | Three visits; wind and sky in every model; next: [[Occupancy Model]] |
| [[Underdispersion]] | Intervals too wide (conservative) | [[Generalized Poisson Distribution]] refit: same conclusions |
| Weak [[Spatial Autocorrelation]] | Intervals slightly narrow | Spatial smooth in a [[Hierarchical GAM]] |
| Hump in residuals ([[Nonlinearity]]) | Straight-line effects wrong at extremes | Smooth terms |
| Wind lowered richness 17% per step | Detection affects counts | Mean wind in every model |
| 2022 cover maps for 2023 surveys | Assumes little change in one year | Could check with 2023 maps |
| Richness ignores [[Abundance]] | Can't see changes in numbers | [[N-Mixture Model]] or per-species models |
| Only five properties | Property variance and 52%/58% rough | [[Bayesian Statistics]] |
| [[Confounding]] with year, dates, partly observers | Leftover property differences uninterpretable | Survey properties in multiple years, rotate observers |
| Sky codes averaged | Treats categories as amounts | Rough index; no sky effect anyway |
| Skewed SpCov3 ([[Skewness]]) | Extreme points can pull the focal slope | Treat focal SpCov3 cautiously |
| 40 points dropped ([[Complete-Case Analysis]]) | Sample may lean to drier points | Unavoidable; stated |
| Roadside and observer not modeled | Possible detection differences | Future detection covariates |

> [!tip] How to talk about a limitation
> Say what it is, what it could do to the results, and what you did or would do about it.

## Related
[[Every weakness points to its next method]] · [[Q36 Other limitations]]

---
*Map:* [[MOC - The Project]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
