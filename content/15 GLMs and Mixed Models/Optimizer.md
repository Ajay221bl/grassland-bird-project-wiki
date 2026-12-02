---
title: "Optimizer"
type: atomic
tags:
  - atomic
  - glms-and-mixed-models
aliases:
  - "Optimization"
description: "The algorithm that searches for the parameter values maximizing the likelihood."
---

**In one line:** The optimizer climbs the likelihood hill.

## From first principles
With seven parameters there are infinitely many combinations. The optimizer starts somewhere, takes steps uphill, and stops when it can't climb further. Problems: it may stop short ([[Convergence]] warning) or hit a wall ([[Singular Fit]]).

## Connections
- **Builds on:** [[Maximum Likelihood]]
- **Leads to:** [[bobyqa]], [[Convergence]], [[Hessian]]

---
*Map:* [[MOC - GLMs and Mixed Models]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
