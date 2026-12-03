---
title: "Link Function"
type: atomic
tags:
  - atomic
  - glms-and-mixed-models
aliases:
  - "Link"
description: "The function that connects the expected count to the sum of effects."
---

**In plain words:** The link function translates between the "add up the effects" scale and the real scale of the data.

## What it means
Counts must be positive, but a sum of effects can be any number, even negative. A link function fixes this by connecting the two, so the model can never predict something impossible. For counts the usual choice is the [[Log Link]].

## Related
- **Read first:** [[Linear Predictor]]
- **Read next:** [[Log Link]], [[Generalized Linear Model]]

---
*Map:* [[MOC - GLMs and Mixed Models]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
