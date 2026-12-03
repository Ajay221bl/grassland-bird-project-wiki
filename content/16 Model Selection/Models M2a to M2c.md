---
title: "Models M2a to M2c"
type: atomic
tags:
  - atomic
  - model-selection
aliases:
  - "M2a"
  - "M2b"
  - "M2c"
  - "M2"
description: "Spatial covariance at one window size alone, plus wind, sky and property."
---

**In plain words:** The M2 models are the "pattern only" models: how trees and grass are arranged, at one window size.

| | All species AICc (behind best) | Focal AICc (behind best) |
|:--|:--:|:--:|
| M2a, 90 m window | 1,922.3 (31.2) | 893.2 (34.5) |
| M2b, 270 m window | 1,912.1 (21.0) | 896.5 (37.7) |
| M2c, 810 m window | 1,899.9 (8.8) | 900.9 (42.1) |

For all species, M2a was slightly worse than the property-only model: its extra ingredient didn't improve the fit enough to pay for itself.

## Related
- **Read first:** [[Spatial Covariance]], [[Window Size]]
- **Read next:** [[Models M3a to M3c]], [[Q25 Why does M2a do worse than the null]]

---
*Map:* [[MOC - Model Selection]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
