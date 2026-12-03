---
title: "Stray Spaces in Codes"
type: atomic
tags:
  - atomic
  - wrangling
aliases:
  - "Stray spaces"
description: "Invisible spaces in text codes that make one category look like two."
---

**In plain words:** To a computer, " FISP" (with a space) and "FISP" are two different words, so stray spaces must be removed.

## What it means
Computers compare text letter by letter, and a space counts as a letter. So a species code with an extra space looks like a new species, and the species count would be wrong.

## In this project
The raw file had " FISP", "EUST " and the observer code "EAL ". Because of this, the raw file shows 91 species codes for 89 species. The `read_csv()` function trims these spaces automatically, and `str_trim()` does it again as a safety net. (Base R's `read.csv()` keeps the spaces and finds 91.)

## Related
- **Read first:** [[Four-Letter Alpha Code]]
- **Read next:** [[str_trim() and str_extract()]], [[read_csv() and write_csv()]]

---
*Map:* [[MOC - Data Wrangling]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
