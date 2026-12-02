---
title: "Log Link"
type: atomic
tags:
  - atomic
  - glms-and-mixed-models
aliases:
  - "log link"
description: "log(\u03bb) = \u03b7, so \u03bb = exp(\u03b7): positive predictions and multiplicative effects."
---

**In one line:** Model the log of the count, and effects become percentages.

## From first principles
exp(η) is always positive. And exp(a + b) = exp(a) × exp(b), so adding on the log scale multiplies on the count scale. "10% more species" is the natural language of counts.

![[fig_loglink.png]]

## In this project
One SD of SpCov27 moves log(λ) down by 0.061 and multiplies λ by 0.94, from 11.29 to 10.62.

## Connections
- **Builds on:** [[Link Function]], [[Logarithm]], [[Exponential and e]]
- **Leads to:** [[Rate Ratio]], [[Figure - The Log Link]]

---
*Map:* [[MOC - GLMs and Mixed Models]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
