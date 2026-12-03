---
title: "AIC"
type: atomic
tags:
  - atomic
  - model-selection
aliases:
  - "Akaike Information Criterion"
description: "A model score: lack of fit plus 2 points for each parameter. Lower is better."
---

**In plain words:** AIC is a score for a model: how badly it fits, plus a penalty of 2 for each ingredient. Lower is better.

## What it means
AIC = −2 × log-likelihood + 2 × K. The first part measures lack of fit; the second is the price of complexity. Akaike (1974) showed that AIC estimates how much information is lost when a model stands in for reality ([[Kullback-Leibler Information]]). Only differences between models fitted to the same data mean anything.

## Related
- **Read first:** [[Log-Likelihood]], [[K Number of Parameters]]
- **Read next:** [[AICc]], [[Delta AICc]], [[Why fit must pay rent for complexity]]

---
*Map:* [[MOC - Model Selection]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
