---
title: "Akaike Weight"
type: atomic
tags:
  - atomic
  - model-selection
aliases:
  - "Weight"
  - "w"
  - "Akaike weights"
description: "Each model's share of the support among the models compared; all weights add up to 1."
---

**In plain words:** An Akaike weight is a model's share of the support. Read it as the chance that this model is the best one in your set.

## What it means
Each model's ΔAICc is turned into a share, and all the shares add up to 1. A model far behind gets almost zero. (Formula: weight = exp(−Δ/2) divided by the sum of exp(−Δ/2) over all models.)

![[fig_aicc_weights.png]]

## In this project
- All species: M3c has 0.97.
- Focal: M3a 0.58 and M1 0.24.

## Related
- **Read first:** [[Delta AICc]]
- **Read next:** [[Evidence Ratio]], [[Model Averaging]], [[Q23 What does a weight of 0.97 mean]]

---
*Map:* [[MOC - Model Selection]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
