---
title: "paste() and as.formula()"
type: atomic
tags:
  - atomic
  - r-basics
aliases:
  - "paste"
  - "as.formula"
description: "paste() joins text; as.formula() turns text into a model formula."
---

**In one line:** Build eight formulas as text, then make them real.

```r
as.formula(paste(response, "~", habTerms, "WindMean + SkyMean + (1|Site)"))
```

## Connections
- **Builds on:** [[Model Formula]]
- **Leads to:** [[Writing Functions]], [[Candidate Model Set]]

---
*Map:* [[MOC - R Language Basics]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
