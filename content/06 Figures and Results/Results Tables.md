---
title: "Results Tables"
type: result
tags:
  - result
  - figures-and-results
aliases:
  - "Results"
  - "Model selection tables"
description: "Every number in the results files, in readable tables."
---

**In plain words:** All the key numbers from the results files in one place. K = number of estimated parameters, Δ = AICc difference from the best model (smaller is better, 0 is best), w = Akaike weight (share of support).

## Model selection (AICc)
| Model | K | All AICc | Δ | w | Focal AICc | Δ | w |
|:--|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| M0 Null | 4 | 1920.5 | 29.5 | <0.01 | 901.5 | 42.7 | <0.01 |
| M1 Cover | 6 | 1901.2 | 10.1 | 0.01 | 860.6 | 1.8 | 0.24 |
| M2a 0.81 ha | 5 | 1922.3 | 31.2 | <0.01 | 893.2 | 34.5 | <0.01 |
| M2b 7.29 ha | 5 | 1912.1 | 21.0 | <0.01 | 896.5 | 37.7 | <0.01 |
| M2c 65.61 ha | 5 | 1899.9 | 8.8 | 0.01 | 900.9 | 42.1 | <0.01 |
| M3a 0.81 ha | 7 | 1903.3 | 12.2 | <0.01 | 858.8 | 0.0 | 0.58 |
| M3b 7.29 ha | 7 | 1899.5 | 8.4 | 0.01 | 862.5 | 3.7 | 0.09 |
| M3c 65.61 ha | 7 | 1891.1 | 0.0 | 0.97 | 862.5 | 3.8 | 0.09 |

## Effect sizes (rate ratio, 95% CI)
| Predictor | All species (M3c) | Focal (M3a) | Focal (M1) |
|:--|:-:|:-:|:-:|
| Spatial covariance | 0.94 (0.91–0.97), 65.61 ha | 1.15 (0.99–1.34), 0.81 ha | |
| Tree cover | 1.05 (1.01–1.08) | 0.65 (0.56–0.75) | 0.63 (0.54–0.72) |
| Scrub cover | 1.05 (1.02–1.09) | 1.01 (0.91–1.12) | 0.99 (0.89–1.10) |
| Wind (mean) | 0.83 (0.77–0.90) | 1.02 (0.82–1.28) | 1.03 (0.82–1.29) |
| Sky (mean) | 1.05 (0.98–1.13) | 1.02 (0.78–1.35) | 0.96 (0.73–1.26) |

Baselines (intercepts): M3c 2.470 on the log scale, which is about 11.8 species at an average point; M3a −0.282, about 0.75 focal species.

## Property variance
| Response | No habitat (M0) | Best model | How much it shrank |
|:--|:-:|:-:|:-:|
| All species | 0.0169 | 0.0081 | 52% |
| Focal | 0.216 | 0.090 | 58% |

## Property effects (times the average property)
| Property | All, M0 | All, M3c | Focal, M0 | Focal, M3a |
|:-:|:-:|:-:|:-:|:-:|
| BK | 0.82 | 0.89 | 1.94 | 1.44 |
| CR | 1.19 | 1.11 | 0.85 | 0.98 |
| DC | 1.05 | 1.03 | 0.94 | 0.94 |
| HB | 1.05 | 1.06 | 0.52 | 0.65 |
| HO | 0.93 | 0.93 | 1.29 | 1.20 |

## Richness by property
| Property | n | All mean | Var | Var/mean | Focal mean | Var | Var/mean |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| BK | 94 | 9.00 | 14.32 | 1.59 | 1.64 | 0.71 | 0.43 |
| CR | 35 | 14.40 | 9.01 | 0.63 | 0.63 | 0.42 | 0.66 |
| DC | 93 | 12.54 | 8.01 | 0.64 | 0.72 | 0.88 | 1.22 |
| HB | 62 | 12.44 | 7.63 | 0.61 | 0.35 | 0.40 | 1.12 |
| HO | 92 | 10.30 | 7.25 | 0.70 | 1.09 | 0.74 | 0.68 |

## Diagnostics of the best models
| Check | All species (M3c) | Focal (M3a) |
|:--|:-:|:-:|
| Converged, not singular | Yes (all 16) | Yes |
| Dispersion ratio | 0.73 (p < 0.001) | 0.61 (p < 0.001) |
| DHARMa KS p | 0.11 | 0.017 |
| DHARMa outlier p | 0.1 | 0.82 |
| Quantile test | Significant (hump) | Significant |
| Moran's I (expected −0.0027) | 0.050 (p 1.2e-8) | 0.042 (p 1.3e-6) |
| Generalized Poisson | same ranking, M3c w 0.99, ratio 0.74 | same ranking, M3a 0.64 / M1 0.21, ratio 0.78 |

## Habitat correlations (Spearman)
| | SpCov3 | SpCov9 | SpCov27 | Tree50 | Scrub50 |
|:--|:-:|:-:|:-:|:-:|:-:|
| SpCov3 | 1 | 0.62 | 0.47 | −0.29 | −0.28 |
| SpCov9 | 0.62 | 1 | 0.76 | −0.39 | −0.28 |
| SpCov27 | 0.47 | 0.76 | 1 | −0.34 | −0.24 |
| Tree50 | −0.29 | −0.39 | −0.34 | 1 | −0.02 |
| Scrub50 | −0.28 | −0.28 | −0.24 | −0.02 | 1 |

Source: the 11 files in GrasslandBirdRichness_Results from the November 19, 2026 run. See [[Output Files]].

## Related
[[AICc]] · [[Rate Ratio]] · [[Property Variance]] · [[Model Diagnostics]] · [[Collinearity]]

---
*Map:* [[MOC - Figures and Results]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
