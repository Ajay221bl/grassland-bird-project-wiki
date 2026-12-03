---
title: "Why two layers of dependence need two fixes"
type: molecular
tags:
  - molecular
  - molecular-insights
description: "Visits repeat within points, and points cluster within properties; each repetition needs its own fix."
---

**Short answer:** The data repeat themselves in two ways. Each needs its own fix, or the results look more certain than they really are.

## Step by step
1. **Layer 1:** each point was visited three times. The three visits to one point share the same habitat and the same birds, so they are not separate pieces of evidence. See [[Independence]] and [[Pseudoreplication]].
2. **Fix 1:** combine the three visits into one number per point: the total number of different species ([[Cumulative Richness]]). Now each point is one row. The point is the [[Sampling Unit]].
3. **Layer 2:** points on the same property share the same year, survey dates, management and observers. They are also not fully separate.
4. **Fix 2:** give each property its own baseline ([[Random Intercept]]).
5. **A weaker third layer:** points close together may be alike ([[Spatial Autocorrelation]]). This was tested, found to be weak, and not fixed.

```mermaid
flowchart TB
  P[Property: same year, dates, management] --> S1[Point] & S2[Point] & S3[Point]
  S1 --> V1[Visit 1] & V2[Visit 2] & V3[Visit 3]
```

## What goes wrong if you skip this
The model thinks it has more independent evidence than it does, so the error bars come out too narrow. Dr. Roberts took points off the Report for this.

## If someone asks
"Visits were combined into one total per point, and each property got its own baseline, because points on the same property are more alike."

---
*Map:* [[MOC - Molecular Insights]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
