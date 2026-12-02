---
title: "Why no statistics can separate property from year"
type: molecular
tags:
  - molecular
  - molecular-insights
description: "Confounding is a design problem."
---

## The question
Why can't the model tell whether a property is different or its survey year was?

## Built from
- [[Confounding]], [[Breeding Season]], [[Observer]], [[Random Intercept]].

## The reasoning
1. To separate two causes, you need cases where they differ.
2. Every property appears in one year and one date window. No property is seen in two years.
3. So "property effect" and "year effect" are the same column of numbers. No model can split one column into two.
4. The random intercept absorbs the bundle without naming its parts.
5. Habitat is safer: it varies *within* properties, so most habitat evidence compares points surveyed the same year.

## So in this project
Leftover property differences are reported but not interpreted. The fix is design: survey each property in several years, same date window, rotating observers.

> [!tip] The insight
> You can't analyze your way out of a design. You can only design your way out.

---
*Map:* [[MOC - Molecular Insights]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
