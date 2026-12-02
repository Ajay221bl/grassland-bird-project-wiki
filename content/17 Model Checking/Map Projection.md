---
title: "Map Projection"
type: atomic
tags:
  - atomic
  - model-checking
aliases:
  - "Projected coordinates"
description: "Converting latitude and longitude to flat x-y coordinates in meters."
---

**In one line:** Flatten the globe before measuring distances.

## In this project
Distances were computed on raw degrees. At 35° N a degree of longitude is 82% of a degree of latitude, so east-west distances are slightly overstated. A check in km gave the same I to two decimals. Cleaner practice: project first.

## Connections
- **Builds on:** [[Latitude and Longitude]]
- **Leads to:** [[Moran's I]], [[Limitations]]

---
*Map:* [[MOC - Model Checking]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
