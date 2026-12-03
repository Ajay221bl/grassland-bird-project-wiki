---
title: "Data Pipeline"
type: atomic
tags:
  - atomic
  - wrangling
aliases:
  - "Pipeline"
  - "Wrangling pipeline"
description: "The chain of steps that turns the raw files into the table the models use."
---

**In plain words:** The data pipeline is the list of cleaning steps, in order, from raw bird records to one tidy row per point.

![[fig_pipeline.png]]

| Step | Name in R | Rows | What happens |
|:--:|:--|:--:|:--|
| 1 | `rawDat` | 7,742 records | Read the bird file, trim stray spaces, get the property from the point name |
| 2 | `groundDat` | 7,623 | Keep only records with a bird on the ground |
| 3 | `visitDat` | 1,250 visits | One row per visit, with wind and sky |
| 4 | `richnessSum` | 1,249 | Number of species per visit (all and focal) |
| 5 | `birdVisits` | 1,250 visits at 416 points | Join steps 3 and 4; a visit with no ground species gets 0 |
| 6 | `habClean` | 416 points | Rename the habitat columns, build tree cover and scrub cover |
| 7 | `datClean` | 1,130 visits at 376 points | Add habitat, drop points with missing habitat |
| 8 | `ptVisits` | 1,128 | Drop the bad HO55 record, keep the first visit of each round |
| 9 | `ptRichness` | 376 | Count species across the three visits for each point |
| 10 | [[ptClean]] | 376 | Final table: one row per point |

## Related
- **Read first:** [[Tidy Data]], [[USGS Data Release]]
- **Read next:** [[ptClean]], [[Wrangling Script Walkthrough]]

---
*Map:* [[MOC - Data Wrangling]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
