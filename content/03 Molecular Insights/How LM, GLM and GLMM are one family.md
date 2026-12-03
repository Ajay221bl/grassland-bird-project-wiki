---
title: "How LM, GLM and GLMM are one family"
type: molecular
tags:
  - molecular
  - molecular-insights
description: "A straight line, a straight line for counts, and a straight line for counts with group baselines: one idea built up in steps."
---

**Short answer:** These are not three different tools. Each one is the same straight-line idea with one fix added.

## Step by step
1. **[[Linear Model]] (LM):** a straight line plus random scatter. Good for measurements like height.
2. **[[Generalized Linear Model]] (GLM):** same line, but it uses a count distribution (Poisson) and a log scale. Good for counts.
3. **Mixed model:** let each group (here, each property) have its own starting level. This is a [[Random Intercept]].
4. **[[GLMM]]:** do both fixes at once. That is what you used.

```mermaid
flowchart LR
  LM[Linear model<br/>straight line] -->|counts| GLM[GLM<br/>Poisson + log scale]
  GLM -->|points grouped in properties| GLMM[GLMM<br/>+ own baseline for each property]
```

## In this project
All 16 models (8 for all species, 8 for focal species) are Poisson GLMMs with `(1|Site)`, meaning "each property gets its own baseline".

## If someone asks
"It's a Poisson GLMM: a regression for counts, with a separate baseline for each of the five properties, because points on the same property are more alike."

---
*Map:* [[MOC - Molecular Insights]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
