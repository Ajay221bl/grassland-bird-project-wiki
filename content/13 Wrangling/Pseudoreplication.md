---
title: "Pseudoreplication"
type: atomic
tags:
  - atomic
  - wrangling
description: "Treating repeated or linked measurements as if they were independent (Hurlbert 1984)."
---

**In plain words:** Pseudoreplication is counting the same evidence more than once, as if you had more data than you really do.

## What it means
Hurlbert (1984) named this mistake: measuring one unit many times and analyzing the measurements as if they came from many units. The math cannot tell the difference; it just sees more rows and becomes overconfident.

## In this project
Treating 1,128 visits as independent rows would pretend you had three times the information. Combining visits into [[Cumulative Richness]] removes that problem, and the property baseline `(1|Site)` handles points within properties.

## Related
- **Read first:** [[Independence]], [[Sampling Unit]]
- **Read next:** [[Random Intercept]], [[Why two layers of dependence need two fixes]]

---
*Map:* [[MOC - Data Wrangling]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
