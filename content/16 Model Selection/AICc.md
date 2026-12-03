---
title: "AICc"
type: atomic
tags:
  - atomic
  - model-selection
aliases:
  - "AIC corrected"
  - "Small-sample AIC"
description: "AIC with an extra penalty for small samples."
---

**In plain words:** AICc is AIC with a small-sample correction. Lower is better.

## What it means
AICc = AIC + 2K(K + 1) / (n − K − 1). The correction is big when you have few data points compared with the number of ingredients, and tiny when you have many.

## Worked example, best all-species model (M3c)
| Step | Calculation | Result |
|:--|:--|:--:|
| Lack of fit | −2 × (−938.385) | 1,876.770 |
| Penalty | 2 × 7 | 14 |
| AIC | sum | 1,890.770 |
| Correction | 2 × 7 × 8 / (376 − 7 − 1) | 0.304 |
| AICc | | 1,891.074 |

## In this project
The corrections were only 0.11 to 0.30, so AICc and AIC rank your models the same way. Burnham and Anderson (2002) recommend AICc when the number of data points per parameter is below 40; here it is about 54. Dr. Roberts asked for AICc.

```r
-2 * (-938.385) + 2 * 7 + 2 * 7 * 8 / (376 - 7 - 1)   # 1891.074
```

## Related
- **Read first:** [[AIC]], [[Sample Size n]]
- **Read next:** [[Delta AICc]], [[model.sel()]], [[Q20 Why AICc]]

---
*Map:* [[MOC - Model Selection]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
