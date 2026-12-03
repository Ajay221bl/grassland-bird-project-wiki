---
title: "paste() and as.formula()"
type: atomic
tags:
  - atomic
  - r-basics
aliases:
  - "paste"
  - "as.formula"
description: "paste() joins pieces of text; as.formula() turns text into a model formula."
---

**In plain words:** The script writes each model formula as text with `paste()`, then turns it into a real formula with `as.formula()`.

```r
as.formula(paste(response, "~", habTerms, "WindMean + SkyMean + (1|Site)"))
```

## Related
- **Read first:** [[Model Formula]]
- **Read next:** [[Writing Functions]], [[Candidate Model Set]]

---
*Map:* [[MOC - R Language Basics]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
