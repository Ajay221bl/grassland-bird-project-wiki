---
title: "Normal Distribution"
type: atomic
tags:
  - atomic
  - statistics-foundations
aliases:
  - "Gaussian"
  - "Bell curve"
description: "The symmetric bell-shaped curve, described by an average and an SD."
---

**In plain words:** The normal distribution is the familiar bell curve.

## What it means
When many small, independent influences add up, the result tends to look like a bell. That is why the bell curve is so common. It is symmetric and allows any value, including negatives and decimals, which is why it fits counts poorly.

## In this project
It is used for the property baselines: they are assumed to scatter around zero in a bell shape. It is also where the number 1.96 in confidence intervals comes from: 95% of a bell curve lies within 1.96 SDs of its center.

```r
qnorm(0.975)   # 1.96
```

## Related
- **Read first:** [[Continuous and Discrete]]
- **Read next:** [[Wald Interval]], [[Random Intercept]], [[Linear Model]]

---
*Map:* [[MOC - Statistics Foundations]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
