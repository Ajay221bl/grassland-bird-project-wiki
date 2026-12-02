---
title: "lapply() and sapply()"
type: atomic
tags:
  - atomic
  - r-basics
aliases:
  - "lapply"
  - "sapply"
description: "Apply a function to every element of a list; sapply simplifies to a vector."
---

**In one line:** Do the same thing to everything in a list.

```r
lapply(mods, function(f) glmer(f, family = "poisson", data = ptClean))
```

## Connections
- **Builds on:** [[Writing Functions]]
- **Leads to:** [[lme4 and glmer()]], [[Candidate Model Set]]

---
*Map:* [[MOC - R Language Basics]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
