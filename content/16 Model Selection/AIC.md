---
title: "AIC"
type: atomic
tags:
  - atomic
  - model-selection
aliases:
  - "Akaike Information Criterion"
description: "\u22122 log L + 2K: lack of fit plus a penalty of 2 per parameter. Lower is better."
---

**In one line:** AIC scores fit, then charges rent for every parameter.

## From first principles
−2 log L measures lack of fit. 2K is the price of complexity. Akaike (1974) showed AIC estimates the information lost when a model approximates reality ([[Kullback-Leibler Information]]). Only differences between models fit to the same data mean anything.

## Connections
- **Builds on:** [[Log-Likelihood]], [[K Number of Parameters]]
- **Leads to:** [[AICc]], [[Delta AICc]], [[Why fit must pay rent for complexity]]

---
*Map:* [[MOC - Model Selection]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
