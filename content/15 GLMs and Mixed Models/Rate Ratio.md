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
description: "exp(\u03b2): the factor by which the expected count changes per unit of a predictor."
---

**In one line:** Exponentiate a coefficient and you get a multiplier.

## From first principles
RR = e^β. Percent change = 100 × (RR − 1). RR = 1 no effect. Effects compound: two units means multiplying twice.

| Effect | RR (95% CI) | Meaning |
|:--|:--:|:--|
| SpCov27, all species | 0.94 (0.91–0.97) | 6% fewer per SD |
| Tree cover, all species | 1.05 (1.01–1.08) | 5% more per SD |
| Scrub cover, all species | 1.05 (1.02–1.09) | 5% more per SD |
| Wind, all species | 0.83 (0.77–0.90) | 17% fewer per step |
| Tree cover, focal | 0.65 (0.56–0.75) | 35% fewer per SD |
| SpCov3, focal | 1.15 (0.99–1.34) | 15% more, uncertain |

## Connections
- **Builds on:** [[Log Link]], [[Slope]]
- **Leads to:** [[Per-SD Effect]], [[Figure - Rate Ratio Dot Plot]], [[Q17 How do you read a rate ratio]]

---
*Map:* [[MOC - GLMs and Mixed Models]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
