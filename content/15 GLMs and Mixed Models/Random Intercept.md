---
title: "Random Intercept"
type: atomic
tags:
  - atomic
  - glms-and-mixed-models
aliases:
  - "(1"
description: "Site); Random intercept for property"
---

**In one line:** Each property gets its own starting level; all share the same slopes.

## From first principles
Write the intercept for property j as β0 + uⱼ, with uⱼ ~ Normal(0, σ²). In R, `(1|Site)`: "1" is the intercept, "|Site" means "varying by Site". On the log scale, uⱼ multiplies expected richness by exp(uⱼ).

![[fig_random_intercepts.png]]

## In this project
After habitat, all-species multipliers range from ×0.89 (BK) to ×1.11 (CR); focal from ×0.65 (HB) to ×1.44 (BK).

## Connections
- **Builds on:** [[Random Effect]], [[Intercept]]
- **Leads to:** [[Property Variance]], [[Why the random intercept moved from point to property]]

---
*Map:* [[MOC - GLMs and Mixed Models]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
