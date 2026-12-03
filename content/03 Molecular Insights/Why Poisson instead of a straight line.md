---
title: "Why Poisson instead of a straight line"
type: molecular
tags:
  - molecular
  - molecular-insights
description: "Species counts are whole numbers that can't go below zero; a Poisson model respects that and a straight line doesn't."
---

**Short answer:** A species count is a whole number that can never be negative. An ordinary straight-line regression doesn't know that. A Poisson model does.

## Step by step
1. A species count is 0, 1, 2, 3 and so on. It can't be 2.5 or −1. See [[Count Data]].
2. An ordinary straight-line regression ([[Linear Model]]) can predict negative numbers, and it assumes the scatter is the same size everywhere.
3. The [[Poisson Distribution]] was made for counts: it only gives whole numbers of zero or more, and it expects more scatter when the average is bigger.
4. The model works on the log scale ([[Log Link]]), so its predictions are always positive.
5. A side effect: effects come out as "times" (multipliers), like "0.65 times as many species", which is easy to say as a percentage. These are [[Rate Ratio|rate ratios]].

## In this project
Every model is a Poisson model with a log link, and every effect is reported as a rate ratio.

## If someone asks
"Species counts are whole numbers that can't go below zero, so I used a Poisson model, which is built for counts. A straight line could predict negative species."

---
*Map:* [[MOC - Molecular Insights]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
