---
title: "Why the models were written down before fitting"
type: molecular
tags:
  - molecular
  - molecular-insights
description: "All eight models were planned in advance instead of adding terms one at a time."
---

**Short answer:** All eight models were decided before looking at results, then compared once. Building a model step by step makes the winner look better than it really is.

## Step by step
1. Every comparison on the same data includes some luck.
2. In [[Stepwise Selection]], the winner of round one goes into round two, so round two inherits round one's luck.
3. The final model then looks more certain than it should. In the Report, the best model got a weight of 1.00, which was too confident.
4. In the Final Draft, all eight models were written down first ([[Candidate Model Set]]), fitted the same way, and compared once.
5. One function, `fitCandidates()`, fits all eight, so they are built identically. See [[Writing Functions]].

## In this project
Eight models per response, one AICc table each. This was one of Dr. Roberts' Report comments.

## If someone asks
"I wrote down all eight models in advance and compared them once, instead of adding terms step by step, which my advisor pointed out makes the winner look too good."

---
*Map:* [[MOC - Molecular Insights]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
