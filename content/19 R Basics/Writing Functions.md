---
title: "Writing Functions"
type: atomic
tags:
  - atomic
  - r-basics
aliases:
  - "function()"
  - "Custom function"
description: "Making your own function so a set of steps can be reused."
---

**In plain words:** You can write your own functions to package steps you use more than once.

## In this project
Your analysis script defines `fitCandidates()` (fits all eight models), `convCheck()` (checks fitting), `coefTable()` (makes the effects table), `siteVar()` (gets the property variance), `propEffects()`, `getNum()` and `closeModels()`. One function fits all eight models for each response, so every model is built exactly the same way.

## Related
- **Read first:** [[Function]]
- **Read next:** [[lapply() and sapply()]], [[paste() and as.formula()]]

---
*Map:* [[MOC - R Language Basics]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
