---
title: "bobyqa"
type: atomic
tags:
  - atomic
  - glms-and-mixed-models
aliases:
  - "BOBYQA"
description: "A derivative-free optimizer used by the project's glmer fits."
---

**In one line:** A robust hill-climber that doesn't need slopes.

## In this project
`control = glmerControl(optimizer = "bobyqa")`. Tends to be more reliable for these models than the default.

## Connections
- **Builds on:** [[Optimizer]]
- **Leads to:** [[glmerControl()]], [[Convergence]]

---
*Map:* [[MOC - GLMs and Mixed Models]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
