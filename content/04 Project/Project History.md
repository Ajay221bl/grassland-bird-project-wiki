---
title: "Project History"
type: project
tags:
  - project
  - project
aliases:
  - "History"
  - "Decision log"
description: "How the project changed from Proposal to Report to Final Draft, and why."
---

| Stage | Design | What changed it |
|:--|:--|:--|
| Proposal (Sept) | Richness per point-visit among properties; property fixed; wind and sky; random intercept for point | Dr. Roberts: keep the point intercept; add real habitat data (tree, shrub, spatial covariance) |
| Project Report (Oct 13) | Visits as rows; point intercept; habitat added; two-step selection | Report feedback (Nov 17, −2 points) |
| Final Draft (Nov 19) | One row per point; `(1|Site)`; eight models a priori; AICc once; convergence recorded; diagnostics and sensitivity checks | Final audit fixed [[HO55 Data-Entry Fix|HO55]] |
| Presentation (Dec 3) | 5 to 7 minutes + 2 minutes of questions | This wiki |

## How each Report comment was handled
| Comment | Change | Where |
|:--|:--|:--|
| Use AICc | Models ranked by [[AICc]] | Analysis lines 177 to 180 |
| Stepwise bias | Eight models a priori, compared once ([[Stepwise Selection]]) | Analysis 117 to 156 |
| Singular fits | Convergence recorded; none ([[Singular Fit]]) | Analysis 158 to 173 |
| Visits ignored site autocorrelation | One row per point + `(1|Site)` | Wrangling 177 to 231 |

## What changed in the answer
Report: property + habitat model won with weight 1.00. Final: habitat matters, removes about half the property differences; best model clear for all species, not for focal; leftover property differences uninterpretable. More modest, more trustworthy.

## Connections
[[Dr. Roberts' Feedback]] · [[Why the random intercept moved from point to property]] · [[Why the models were written down before fitting]] · [[Q44 How did the project change]]

---
*Map:* [[MOC - The Project]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
