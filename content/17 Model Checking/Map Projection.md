---
title: "Map Projection"
type: atomic
tags:
  - atomic
  - model-checking
aliases:
  - "Projected coordinates"
description: "Converting latitude and longitude into flat x-y coordinates in meters."
---

**In plain words:** A map projection flattens the round Earth into x-y coordinates in meters, so distances can be measured properly.

## In this project
Distances were calculated straight from degrees. In Arkansas a degree of longitude is about 82% as long as a degree of latitude, so east-west distances were slightly overstated. A check using kilometers gave the same Moran's I to two decimals, so it doesn't matter here. Projecting first would be the cleaner practice.

## Related
- **Read first:** [[Latitude and Longitude]]
- **Read next:** [[Moran's I]], [[Limitations]]

---
*Map:* [[MOC - Model Checking]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
