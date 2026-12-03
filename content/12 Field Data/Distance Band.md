---
title: "Distance Band"
type: atomic
tags:
  - atomic
  - field-data
aliases:
  - "Distance bands"
  - "Dist_50"
  - "Dist_100"
  - "Dist_400"
description: "A distance ring around the point within which birds were counted."
---

**In plain words:** Birds were written down by how far away they were: 0 to 50 m, 51 to 100 m, or 101 to 400 m.

## What it means
Nearby birds are easy to detect and far ones are hard. Writing down the distance helps separate birds right at the point from birds out in the wider landscape.

## In this project
The columns are `Dist_50` (0 to 50 m), `Dist_100` (51 to 100 m) and `Dist_400` (101 to 400 m). A species counts at a visit if the total across the three bands is above zero ([[Ground Count]]). `Dist_50` was missing once (an American Crow record at HB94); the script treats it as zero.

## Related
- **Read first:** [[Point Count]]
- **Read next:** [[Ground Count]], [[Fly-over]], [[Window Size]]

---
*Map:* [[MOC - Field Data and Survey Design]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
