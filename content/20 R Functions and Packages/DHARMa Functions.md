---
title: "DHARMa Functions"
type: atomic
tags:
  - atomic
  - r-functions-and-packages
aliases:
  - "simulateResiduals"
  - "testDispersion"
  - "testSpatialAutocorrelation"
description: "The DHARMa calls used: simulateResiduals, testDispersion, testSpatialAutocorrelation, plot."
---

**In one line:** Simulate, test dispersion, test space, plot.

```r
simRich <- simulateResiduals(topRich, n = 250)
testSpatialAutocorrelation(simRich, x = ptClean$longitude, y = ptClean$latitude)
```

## Connections
- **Builds on:** [[DHARMa]]
- **Leads to:** [[Scaled Residual]], [[Moran's I]], [[png() and dev.off()]]

---
*Map:* [[MOC - R Functions and Packages]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
