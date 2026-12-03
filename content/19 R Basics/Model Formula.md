---
title: "Model Formula"
type: atomic
tags:
  - atomic
  - r-basics
aliases:
  - "Formula"
description: "\"Response ~ predictors\": the model's structure written as text."
---

**In plain words:** A formula tells R what to predict and from what. `y ~ x` means "predict y from x".

```r
CumRichness ~ Tree50_z + Scrub50_z + WindMean + SkyMean + (1|Site)
```
Read: species count predicted by tree cover, scrub cover, wind and sky, with a separate baseline for each property.

## Related
- **Read first:** [[Response Variable]], [[Covariate]]
- **Read next:** [[paste() and as.formula()]], [[Random Intercept]]

---
*Map:* [[MOC - R Language Basics]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
