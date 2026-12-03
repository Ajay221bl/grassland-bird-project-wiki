---
title: "Uninformative Parameter"
type: atomic
tags:
  - atomic
  - model-selection
aliases:
  - "Pretending variable"
description: "An extra ingredient that adds little but still leaves its model close to the best."
---

**In plain words:** If you add a useless ingredient to a good model, the bigger model still scores nearly as well. That useless ingredient is called an uninformative parameter.

## What it means
A useless ingredient barely improves the fit but costs 2 points, so the bigger model ends up about 2 points behind (or a hair ahead). To spot it, look at that ingredient's uncertainty range: if it comfortably includes "no effect", it is probably uninformative (Anderson and Burnham 2002; Arnold 2010).

## In this project
The best focal model M3a is M1 plus spatial covariance at the 90 m window. That extra effect is 1.15 with a range of 0.99 to 1.34, just including 1. So it is close to this pattern. Tree cover is the clear focal result.

## Related
- **Read first:** [[Two-Unit Rule]], [[Confidence Interval]]
- **Read next:** [[Q22 Why is the focal best model unclear]]

---
*Map:* [[MOC - Model Selection]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
