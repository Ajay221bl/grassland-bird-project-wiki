---
title: "Rate Ratio"
type: atomic
tags:
  - atomic
  - glms-and-mixed-models
aliases:
  - "RR"
  - "Rate ratios"
  - "RateRatio"
description: "exp(effect): the number the expected count is multiplied by for each step of a predictor."
---

**In plain words:** A rate ratio tells you what the expected number of species gets multiplied by for each step up in a predictor. 1 = no effect, below 1 = fewer, above 1 = more.

## What it means
Rate ratio = exp(effect on the log scale). Percent change = (rate ratio − 1) × 100. So 0.94 means 6% fewer and 1.05 means 5% more. Steps multiply: two steps of 0.65 give 0.65 × 0.65 = 0.42 (58% fewer).

| Effect | Rate ratio (95% range) | Meaning |
|:--|:--:|:--|
| Spatial covariance, 810 m window, all species | 0.94 (0.91–0.97) | 6% fewer per step toward "no edge" (so more species at sharp edges) |
| Tree cover, all species | 1.05 (1.01–1.08) | 5% more per 35 points of tree cover |
| Scrub cover, all species | 1.05 (1.02–1.09) | 5% more per 20 points of scrub |
| Wind, all species | 0.83 (0.77–0.90) | 17% fewer detected per step of wind |
| Tree cover, focal | 0.65 (0.56–0.75) | 35% fewer per 35 points of tree cover |
| Spatial covariance, 90 m window, focal | 1.15 (0.99–1.34) | 15% more, but not clear (range includes 1) |

## Related
- **Read first:** [[Log Link]], [[Slope]]
- **Read next:** [[Per-SD Effect]], [[Figure - Rate Ratio Dot Plot]], [[Q17 How do you read a rate ratio]]

---
*Map:* [[MOC - GLMs and Mixed Models]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
