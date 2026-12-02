---
title: "Uninformative Parameter"
type: atomic
tags:
  - atomic
  - model-selection
aliases:
  - "Pretending variable"
description: "A parameter that explains little but lands its model within about 2 AICc of the best."
---

**In one line:** Add a useless term to a good model and it still looks good.

## From first principles
A useless term barely changes log L but costs 2 units. So the bigger model lands about 2 units behind, or even ahead by a hair. Check the extra term's interval: if it comfortably includes "no effect", it's uninformative (Anderson and Burnham 2002; Arnold 2010).

## In this project
Focal M3a = M1 + SpCov3. RR 1.15, CI 0.99 to 1.34, slightly overlapping 1. Close to the pattern; tree cover is the clear focal result.

## Connections
- **Builds on:** [[Two-Unit Rule]], [[Confidence Interval]]
- **Leads to:** [[Q22 Why is the focal best model unclear]]

---
*Map:* [[MOC - Model Selection]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
