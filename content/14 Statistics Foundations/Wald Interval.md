---
title: "Wald Interval"
type: atomic
tags:
  - atomic
  - statistics-foundations
aliases:
  - "Wald CI"
description: "A confidence interval built as estimate \u00b1 1.96 SE."
---

**In one line:** Estimate, plus or minus two-ish SEs.

## In this project
Built on the log scale and exponentiated: −0.0611 ± 1.96 × 0.0173 = (−0.0951, −0.0271) → rate ratio (0.91, 0.97). The `coefTable()` function does this.

```r
exp(-0.0611 + c(-1, 1) * 1.96 * 0.0173)   # 0.909 0.973
```

## Connections
- **Builds on:** [[Confidence Interval]], [[Normal Distribution]]
- **Leads to:** [[Rate Ratio]]

---
*Map:* [[MOC - Statistics Foundations]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
