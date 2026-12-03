---
title: "Every weakness points to its next method"
type: molecular
tags:
  - molecular
  - molecular-insights
description: "Each limitation of the project, and the more advanced method that would fix it."
---

**Short answer:** Each weakness of the project has a known next step. This table is useful for "what would you do next?" questions.

| Weakness | What it means | Next method |
|:--|:--|:--|
| [[Imperfect Detection]] | Some species were missed | [[Occupancy Model]], [[Multi-Species Occupancy Model]] |
| [[Nonlinearity]] | Effects may curve instead of following a straight line | [[Generalized Additive Model]] |
| [[Spatial Autocorrelation]] | Nearby points are slightly alike | A spatial term in a [[Hierarchical GAM]] |
| Rough [[Property Variance]] | Only five properties | [[Bayesian Statistics]] |
| [[Underdispersion]] | Counts vary less than Poisson expects | [[Generalized Poisson Distribution]], [[Conway-Maxwell-Poisson Distribution]] |
| Richness ignores [[Abundance]] | Counts species, not individual birds | [[N-Mixture Model]] |
| [[Confounding]] | Property, year and dates are tangled | Better study design, not better statistics |

## If someone asks
"The next steps would be occupancy models for missed species, a spatial term for nearby points, and surveying each property in more than one year."

---
*Map:* [[MOC - Molecular Insights]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
