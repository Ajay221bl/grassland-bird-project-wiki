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
description: "Relative support for a model within the set, from 0 to 1, summing to 1."
---

**In one line:** The share of evidence each model gets.

## From first principles
wᵢ = exp(−Δᵢ/2) / Σ exp(−Δⱼ/2). All species: the exp(−Δ/2) values sum to 1.0357, so M3c's weight = 1/1.0357 = 0.97.

![[fig_aicc_weights.png]]

## Connections
- **Builds on:** [[Delta AICc]]
- **Leads to:** [[Evidence Ratio]], [[Model Averaging]], [[Q23 What does a weight of 0.97 mean]]

---
*Map:* [[MOC - Model Selection]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
