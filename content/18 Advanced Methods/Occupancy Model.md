---
title: "Occupancy Model"
type: atomic
tags:
  - atomic
  - advanced-methods
aliases:
  - "Occupancy"
  - "Occupancy models"
description: "Separates the probability a species is present (\u03c8) from the probability it is detected (p)."
---

**In one line:** Occupancy models split "is it there?" from "did we notice?".

## From first principles
Repeat visits make it possible. A history 1 0 1 has probability ψ·p·(1 − p)·p. A history 0 0 0 has ψ(1 − p)³ + (1 − ψ): present and missed three times, or absent. Across many points, histories pin down both ψ and p (MacKenzie et al. 2002). Detection can depend on wind or date; occupancy on habitat.

## In this project
The next step. Dr. Roberts: "occupancy modeling is the gold standard approach for assessing habitat associations for unmarked populations. It can also estimate species richness."

## Connections
- **Builds on:** [[Imperfect Detection]], [[Repeat Visits]], [[Detection Probability]]
- **Leads to:** [[Occupancy Probability (psi)]], [[Detection History]], [[Multi-Species Occupancy Model]]

---
*Map:* [[MOC - Advanced Methods]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
