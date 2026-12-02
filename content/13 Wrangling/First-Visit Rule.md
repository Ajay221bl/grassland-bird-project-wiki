---
title: "First-Visit Rule"
type: atomic
tags:
  - atomic
  - wrangling
description: "Keep the earliest visit of each survey round so every point has exactly three visits."
---

**In one line:** One visit per round: the first one.

## From first principles
A rule that works for every case beats a patch for each case. Sort by date and keep the first row per point and round. Any accidental duplicate round disappears.

## In this project
`arrange(PtNum, Date) %>% distinct(PtNum, Survey, .keep_all = TRUE)`. For DC67 it keeps June 7 over June 8. Result: "3: 376", every point exactly three visits.

## Connections
- **Builds on:** [[Survey Round]]
- **Leads to:** [[DC67 Extra Visit]], [[HO55 Data-Entry Fix]], [[distinct()]]

---
*Map:* [[MOC - Data Wrangling]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
