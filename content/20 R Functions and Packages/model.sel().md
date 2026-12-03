---
title: "model.sel()"
type: atomic
tags:
  - atomic
  - r-functions-and-packages
aliases:
  - "MuMIn"
  - "model.sel"
  - "MuMIn::model.sel"
description: "A MuMIn function that makes a ranking table of models by AICc."
---

**In plain words:** `model.sel()` (from the MuMIn package) ranks all the models in one table, with AICc, ΔAICc and weights.

```r
selRich <- model.sel(fitsRich, rank = "AICc")
```

## Related
- **Read first:** [[AICc]], [[Akaike Weight]]
- **Read next:** [[Results Tables]], [[Model Averaging]]

---
*Map:* [[MOC - R Functions and Packages]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
