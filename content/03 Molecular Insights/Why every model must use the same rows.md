---
title: "Why every model must use the same rows"
type: molecular
tags:
  - molecular
  - molecular-insights
description: "AICc can only compare models fitted to exactly the same points."
---

**Short answer:** AICc compares models fitted to the same data. If one model used more points than another, the comparison wouldn't be fair.

## Step by step
1. The fit score ([[Log-Likelihood]]) adds up over every row, so more rows change the score.
2. A model fitted on 390 points can't be fairly compared with one fitted on 376.
3. So every model uses the same 376 points: those with no missing habitat values. That's a [[Complete-Case Analysis]]. See [[Missing Value (NA)]].

## If someone asks
"All models were fitted to the same 376 points, because [[AICc]] can only compare models fitted to identical data."

---
*Map:* [[MOC - Molecular Insights]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
