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
description: "The DHARMa commands used: simulate, test spread, test nearby similarity, plot."
---

**In plain words:** These DHARMa commands simulate fake data from the model, test the spread, test whether nearby points are too similar, and draw the check plots.

```r
simRich <- simulateResiduals(topRich, n = 250)   # 250 fake data sets
testSpatialAutocorrelation(simRich, x = ptClean$longitude, y = ptClean$latitude)
```

## Related
- **Read first:** [[DHARMa]]
- **Read next:** [[Scaled Residual]], [[Moran's I]], [[png() and dev.off()]]

---
*Map:* [[MOC - R Functions and Packages]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
