---
title: "lapply() and sapply()"
type: atomic
tags:
  - atomic
  - r-basics
aliases:
  - "lapply"
  - "sapply"
description: "Do the same thing to every item in a list."
---

**In plain words:** `lapply()` repeats one action for every item in a list, like "fit this model for each of the eight formulas".

```r
lapply(mods, function(f) glmer(f, family = "poisson", data = ptClean))
```
`sapply()` does the same but simplifies the result into a plain list of values.

## Related
- **Read first:** [[Writing Functions]]
- **Read next:** [[lme4 and glmer()]], [[Candidate Model Set]]

---
*Map:* [[MOC - R Language Basics]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
