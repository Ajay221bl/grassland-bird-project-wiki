---
title: "Why two layers of dependence need two fixes"
type: molecular
tags:
  - molecular
  - molecular-insights
description: "Visits within points, points within properties: two problems, two tools."
---

## The question
Why combine visits *and* add a property random intercept?

## Built from
- [[Independence]] and [[Pseudoreplication]]: the problem.
- [[Sampling Unit]]: the point.
- [[Cumulative Richness]]: the fix for layer one.
- [[Random Intercept]]: the fix for layer two.

## The reasoning
1. Three visits to one point share habitat and territorial birds. Not independent.
2. Points on one property share management, year, dates and observers. Not independent either.
3. Combining visits deletes layer one: one row per point.
4. The random intercept models layer two: points on the same property share a deviation.
5. A third, weaker layer, nearby points, shows up as [[Spatial Autocorrelation]] and is checked, not fixed.

```mermaid
flowchart TB
  P[Property: shared year, dates, management] --> S1[Point] & S2[Point] & S3[Point]
  S1 --> V1[Visit 1] & V2[Visit 2] & V3[Visit 3]
```

## What would go wrong otherwise
Standard errors too small, effects that look certain but aren't. Dr. Roberts deducted for exactly this in the Report.

> [!tip] The insight
> Find every way your data repeat themselves. Each repetition needs a name in the model, or it will lie to you.

---
*Map:* [[MOC - Molecular Insights]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
