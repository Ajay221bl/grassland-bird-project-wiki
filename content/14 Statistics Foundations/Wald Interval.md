---
title: "Wald Interval"
type: atomic
tags:
  - atomic
  - statistics-foundations
aliases:
  - "Wald CI"
description: "A confidence interval calculated as estimate \u00b1 1.96 standard errors."
---

**In plain words:** A Wald interval is the simplest way to build a confidence interval: the estimate plus or minus about two standard errors.

## What it means
1.96 standard errors on each side covers 95% (see [[Normal Distribution]]). For your model it is done on the log scale and then turned into a rate ratio with exp().

## In this project
−0.0611 ± 1.96 × 0.0173 gives −0.0951 to −0.0271, which becomes a rate ratio range of 0.91 to 0.97.

```r
exp(-0.0611 + c(-1, 1) * 1.96 * 0.0173)   # 0.909 0.973
```

## Related
- **Read first:** [[Confidence Interval]], [[Normal Distribution]]
- **Read next:** [[Rate Ratio]]

---
*Map:* [[MOC - Statistics Foundations]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
