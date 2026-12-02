---
title: "Pseudoreplication"
type: atomic
tags:
  - atomic
  - wrangling
description: "Treating non-independent observations as independent replicates (Hurlbert 1984)."
---

**In one line:** Pseudoreplication is counting the same evidence twice.

## From first principles
Hurlbert (1984) named the mistake: measuring one unit many times and analyzing it as many units. The math can't tell; it just sees more rows and shrinks the error bars.

## In this project
1,128 visits as independent rows would pretend to triple the information. Combining visits into [[Cumulative Richness]] removes that layer; `(1|Site)` handles points within properties.

## Connections
- **Builds on:** [[Independence]], [[Sampling Unit]]
- **Leads to:** [[Random Intercept]], [[Why two layers of dependence need two fixes]]

---
*Map:* [[MOC - Data Wrangling]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
