---
title: "AICc"
type: atomic
tags:
  - atomic
  - model-selection
aliases:
  - "AIC corrected"
  - "Small-sample AIC"
description: "AIC + 2K(K + 1)/(n \u2212 K \u2212 1): AIC with a small-sample correction."
---

**In one line:** AICc adds an extra penalty when data are few relative to parameters.

## Worked example, M3c
| Step | Calculation | Result |
|:--|:--|:--:|
| Lack of fit | −2 × (−938.385) | 1,876.770 |
| Penalty | 2 × 7 | 14 |
| AIC | sum | 1,890.770 |
| Correction | 112 / 368 | 0.304 |
| AICc | | 1,891.074 |

## In this project
Corrections 0.11 to 0.30, so AICc and AIC rank identically. Burnham and Anderson (2002) recommend AICc when n/K < 40; here n/K ≈ 54. Dr. Roberts asked for it.

```r
-2 * (-938.385) + 2 * 7 + 2 * 7 * 8 / (376 - 7 - 1)   # 1891.074
```

## Connections
- **Builds on:** [[AIC]], [[Sample Size n]]
- **Leads to:** [[Delta AICc]], [[model.sel()]], [[Q20 Why AICc]]

---
*Map:* [[MOC - Model Selection]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
