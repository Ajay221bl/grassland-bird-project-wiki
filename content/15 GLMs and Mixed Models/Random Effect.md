---
title: "Random Effect"
type: atomic
tags:
  - atomic
  - glms-and-mixed-models
aliases:
  - "Random effects"
description: "Group differences treated as a sample from a bell curve, with one number for how much groups differ."
---

**In plain words:** A random effect says "the groups differ" and estimates **how much** they differ, with one number.

## What it means
Instead of five separate property numbers, the model assumes the property differences come from a bell curve centered on zero and estimates how wide that bell curve is (the variance). You learn about properties in general, and each property's estimate borrows strength from the others.

## In this project
Property, written `(1|Site)`. In the property-only model for all species, the variance is 0.0169.

## Related
- **Read first:** [[Fixed Effect]], [[Normal Distribution]]
- **Read next:** [[Random Intercept]], [[Partial Pooling]], [[Property Variance]]

---
*Map:* [[MOC - GLMs and Mixed Models]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
