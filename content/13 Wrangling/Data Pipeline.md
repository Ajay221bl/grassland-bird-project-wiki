---
title: "Data Pipeline"
type: atomic
tags:
  - atomic
  - wrangling
aliases:
  - "Pipeline"
  - "Wrangling pipeline"
description: "The chain of steps that turns raw files into the modeling table."
---

**In one line:** Raw records in, one tidy row per point out.

![[fig_pipeline.png]]

| Step | Object | Rows | What happens |
|:--:|:--|:--:|:--|
| 1 | `rawDat` | 7,742 records | Read the bird file, trim codes, get property from `PtNum` |
| 2 | `groundDat` | 7,623 | Keep records with a bird on the ground |
| 3 | `visitDat` | 1,250 visits | One row per visit with wind and sky |
| 4 | `richnessSum` | 1,249 | Species per visit (all and focal) |
| 5 | `birdVisits` | 1,250 at 416 points | Join 3 and 4; a visit with no ground species gets 0 |
| 6 | `habClean` | 416 points | Rename covariance columns, build Tree50 and Scrub50 |
| 7 | `datClean` | 1,130 at 376 | Join habitat, drop incomplete points, standardize |
| 8 | `ptVisits` | 1,128 | Drop the HO55 record, keep first visit per round |
| 9 | `ptRichness` | 376 | Cumulative richness per point |
| 10 | [[ptClean]] | 376 | One row per point: means, habitat, richness, z-scores |

## Connections
- **Builds on:** [[Tidy Data]], [[USGS Data Release]]
- **Leads to:** [[ptClean]], [[Wrangling Script Walkthrough]]

---
*Map:* [[MOC - Data Wrangling]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
