---
title: "Random Effect"
type: atomic
tags:
  - atomic
  - glms-and-mixed-models
aliases:
  - "Random effects"
description: "Group-level deviations treated as draws from a distribution with an estimated variance."
---

**In one line:** A random effect says groups differ, and estimates how much.

## From first principles
Instead of five free numbers, assume the property deviations come from Normal(0, σ²) and estimate σ². You learn about properties in general, and each property's estimate borrows strength from the others.

## In this project
Property: `(1|Site)`. σ² = 0.0169 in M0 (all species).

## Connections
- **Builds on:** [[Fixed Effect]], [[Normal Distribution]]
- **Leads to:** [[Random Intercept]], [[Partial Pooling]], [[Property Variance]]

---
*Map:* [[MOC - GLMs and Mixed Models]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
