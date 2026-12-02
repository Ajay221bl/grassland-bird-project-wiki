---
title: "Log-Likelihood"
type: atomic
tags:
  - atomic
  - statistics-foundations
aliases:
  - "log L"
  - "logLik"
description: "The logarithm of the likelihood; higher (less negative) is better."
---

**In one line:** Log-likelihood turns a tiny product into a manageable sum.

| λ | log L for counts 9, 12, 13 |
|:--:|:--:|
| 10 | −7.053 |
| 11.33 | −6.798 |
| 13 | −7.133 |

```r
sum(dpois(c(9, 12, 13), 11.33, log = TRUE))   # -6.798
```

## In this project
M3c: −938.38. M0: −956.21. Only comparable between models fit to the same data. Always improves when parameters are added, hence penalties.

## Connections
- **Builds on:** [[Likelihood]], [[Logarithm]]
- **Leads to:** [[AIC]], [[Maximum Likelihood]]

---
*Map:* [[MOC - Statistics Foundations]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
