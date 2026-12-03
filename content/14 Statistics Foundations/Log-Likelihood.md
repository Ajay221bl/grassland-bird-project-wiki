---
title: "Log-Likelihood"
type: atomic
tags:
  - atomic
  - statistics-foundations
aliases:
  - "log L"
  - "logLik"
description: "The log of the likelihood; higher (closer to zero) means a better fit."
---

**In plain words:** The log-likelihood is a fit score. Higher (less negative) means the model fits the data better.

## What it means
Likelihoods are tiny numbers (products of many probabilities), so we take the log, which turns them into manageable sums.

| λ tried | log-likelihood for counts 9, 12, 13 |
|:--:|:--:|
| 10 | −7.053 |
| 11.33 | −6.798 (best) |
| 13 | −7.133 |

```r
sum(dpois(c(9, 12, 13), 11.33, log = TRUE))   # -6.798
```

## In this project
Best all-species model (M3c): −938.38. Property-only model (M0): −956.21. Log-likelihoods can only be compared between models fit to the same data. Adding any predictor always improves it a little, which is why [[AIC]] adds a penalty.

## Related
- **Read first:** [[Likelihood]], [[Logarithm]]
- **Read next:** [[AIC]], [[Maximum Likelihood]]

---
*Map:* [[MOC - Statistics Foundations]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
