---
title: "Why the random intercept moved from point to property"
type: molecular
tags:
  - molecular
  - molecular-insights
description: "The design change between the Project Report and the Final Draft."
---

**Short answer:** In the Report the baseline was per point and it didn't work. In the Final Draft it is per property, which is where the real grouping is.

## Step by step
1. **Report:** each visit was a row ([[Point-Visit]]), with a baseline for each point to handle the repeat visits.
2. The point-level spread came out as exactly zero for all species. That is a [[Singular Fit]]: the model couldn't use that part.
3. Dr. Roberts pointed out that the bigger grouping, points within properties, was ignored.
4. **Final Draft:** visits are combined (one row per point), and the baseline is per property.
5. Bonus: now you can measure how much the property differences shrink when habitat is added ([[Property Variance]]). That directly answers the research question.

## In this project
No singular fits, and a clearer answer to "is it the property or the habitat?". See also [[Why two layers of dependence need two fixes]].

## If someone asks
"In the Report the point-level effect came out as zero, so following my advisor's feedback I combined visits per point and used a baseline for each property instead."

---
*Map:* [[MOC - Molecular Insights]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
