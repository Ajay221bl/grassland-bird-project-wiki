---
title: "Log Link"
type: atomic
tags:
  - atomic
  - glms-and-mixed-models
aliases:
  - "log link"
description: "The model works on log(expected count), so predictions stay positive and effects multiply."
---

**In plain words:** The log link means the model works on the log of the expected count. The practical result: predictions are always positive, and effects act as percentages (multipliers).

## What it means
exp() of anything is positive, so the predicted count can never be negative. And because exp(a + b) = exp(a) × exp(b), adding on the log scale means multiplying on the count scale. So effects come out as "10% more species", which is how counts naturally change.

![[fig_loglink.png]]

## In this project
One step (1 SD) of spatial covariance at the largest window lowers log(expected species) by 0.061, which multiplies expected species by 0.94: from 11.29 to 10.62 at an average point.

## Related
- **Read first:** [[Link Function]], [[Logarithm]], [[Exponential and e]]
- **Read next:** [[Rate Ratio]], [[Figure - The Log Link]]

---
*Map:* [[MOC - GLMs and Mixed Models]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
