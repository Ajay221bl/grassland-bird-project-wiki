---
title: "Why the random intercept moved from point to property"
type: molecular
tags:
  - molecular
  - molecular-insights
description: "The design change from the Project Report to the Final Draft."
---

## The question
Why did the random intercept move from `(1|PtNum)` to `(1|Site)`?

## Built from
- [[Point-Visit]] rows in the Report.
- [[Singular Fit]]: the point variance was estimated at zero for all species.
- [[Property Variance]]: the quantity that answers the research question.
- [[Why two layers of dependence need two fixes]].

## The reasoning
1. Report: visits as rows, point intercept to handle repeats.
2. The point variance hit zero for all species: singular fits.
3. Dr. Roberts: the bigger dependence is points within properties, which was ignored.
4. Final Draft: combine visits (layer one gone), intercept for property (layer two modeled).
5. Bonus: the property variance and its drop with habitat now answer "how much of property is habitat?".

## So in this project
No singular fits, a cleaner question, and a more modest, more trustworthy answer.

> [!tip] The insight
> Put the random effect where the dependence that matters lives, not where it is easiest to see.

---
*Map:* [[MOC - Molecular Insights]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
