---
title: "Candidate Model Set"
type: atomic
tags:
  - atomic
  - model-selection
aliases:
  - "Candidate models"
  - "A priori models"
  - "Eight models"
description: "The models chosen in advance to represent the hypotheses."
---

**In plain words:** The candidate model set is the list of eight models you wrote down before fitting anything.

| Model | Habitat it adds (every model also has wind, sky and the property baseline) | Number of parameters (K) |
|:--|:--|:--:|
| M0 | nothing | 4 |
| M1 | tree + scrub cover | 6 |
| M2a / M2b / M2c | spatial covariance at the 90 / 270 / 810 m window | 5 |
| M3a / M3b / M3c | spatial covariance (one window) + tree + scrub cover | 7 |

## What each comparison answers
- Any habitat model vs M0: H1 versus H2.
- M1 vs M2: does the amount of trees matter, or their arrangement?
- M3 vs M1 and M2: do both add something?
- a vs b vs c: which window size?

## Related
- **Read first:** [[Hypothesis]], [[Exploration, Inference and Prediction]]
- **Read next:** [[Null Model (M0)]], [[Model M1 Cover]], [[Models M2a to M2c]], [[Models M3a to M3c]], [[Why the models were written down before fitting]]

---
*Map:* [[MOC - Model Selection]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
