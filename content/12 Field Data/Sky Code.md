---
title: "Sky Code"
type: atomic
tags:
  - atomic
  - field-data
aliases:
  - "Sky"
  - "SkyMean"
description: "Sky-condition code: 0 clear, 1 partly cloudy, 2 overcast, 4 fog or smoke, 5 drizzle."
---

**In one line:** Sky is a category for viewing conditions.

## From first principles
Codes for categories are labels, not amounts. Fog (4) is not twice overcast (2). Averaging them treats them as a rough index of how bad conditions were.

## In this project
Visits: 725 at 0, 328 at 1, 55 at 2, 6 at 3 (undefined in the README), 13 at 4, 1 at 5. Mean sky per point 0 to 2.67 (average 0.45). No clear effect: all species 1.05 (CI 0.98 to 1.13).

## Connections
- **Builds on:** [[Imperfect Detection]], [[Categorical Variable (Factor)]]
- **Leads to:** [[Detection Covariate]], [[Limitations]]

---
*Map:* [[MOC - Field Data and Survey Design]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
