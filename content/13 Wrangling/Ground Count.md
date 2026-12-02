---
title: "Ground Count"
type: atomic
tags:
  - atomic
  - wrangling
aliases:
  - "GroundCount"
  - "Ground rule"
description: "The sum of a species' counts in the three distance bands; above zero means it counts."
---

**In one line:** A species counts only if at least one bird was on the ground.

## From first principles
Add the three [[Distance Band|distance bands]]. If the total is at least one, the bird used the habitat around the point. Missing band values are treated as 0 with `coalesce()`, because in R anything plus NA is NA.

## In this project
Drops 119 fly-over-only records; keeps 90 with birds on the ground and overhead. The shortcut "keep rows where FlyOver is 0" would have been wrong.

## Connections
- **Builds on:** [[Distance Band]], [[Fly-over]]
- **Leads to:** [[replace_na() and coalesce()]], [[filter()]]

---
*Map:* [[MOC - Data Wrangling]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
