---
title: "Property Variance"
type: atomic
tags:
  - atomic
  - glms-and-mixed-models
aliases:
  - "\u03c3\u00b2"
  - "Site variance"
  - "Variance component"
  - "SiteVar"
description: "The variance of the property baselines: one number for how much properties differ."
---

**In plain words:** The property variance is one number that says how different the properties are from each other.

## What it means
If it is big, properties differ a lot; if it shrinks when you add habitat, then part of the "property" difference was really habitat. That shrinkage is how your project answers its main question.

| Response | Property-only model (M0) | Best habitat model | Drop |
|:--|:--:|:--:|:--:|
| All species | 0.0169 | 0.0081 (M3c) | **52%** |
| Focal | 0.216 | 0.090 (M3a) | **58%** |

In real terms, for all species: in M0 a typical property was within about 0.78 to 1.29 times the average; after habitat, 0.84 to 1.19 times. For focal species: 0.40 to 2.49 times before, 0.56 to 1.80 times after.

## Watch out
It is estimated from only five properties, so it is rough. Say "roughly half".

## Related
- **Read first:** [[Random Effect]], [[Variance]]
- **Read next:** [[How the shrinking property variance answers the property question]], [[VarCorr()]]

---
*Map:* [[MOC - GLMs and Mixed Models]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
