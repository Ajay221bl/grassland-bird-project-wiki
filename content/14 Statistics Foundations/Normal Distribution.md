---
title: "Normal Distribution"
type: atomic
tags:
  - atomic
  - statistics-foundations
aliases:
  - "Gaussian"
  - "Bell curve"
description: "The symmetric bell curve, described by a mean and an SD."
---

**In one line:** The normal is the bell curve.

## From first principles
Add up many small independent influences and the total tends toward a bell shape. That is why the normal appears everywhere. It is symmetric, continuous and runs from minus to plus infinity, which is why it fits counts badly.

## In this project
Used for the property random intercepts: u ~ Normal(0, σ²). Also the source of 1.96 in confidence intervals: 95% of a normal lies within 1.96 SDs.

```r
qnorm(0.975)   # 1.96
```

## Connections
- **Builds on:** [[Continuous and Discrete]]
- **Leads to:** [[Wald Interval]], [[Random Intercept]], [[Linear Model]]

---
*Map:* [[MOC - Statistics Foundations]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
