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

**In one line:** To a computer, " FISP" and "FISP" are different words.

## From first principles
Computers compare text character by character. A space is a character. So a code with a leading space is a new species as far as R is concerned, and richness would double-count it.

## In this project
" FISP", "EUST " and observer "EAL ". The raw file shows 91 codes for 89 species. `read_csv()` trims ends by default; `str_trim()` is a second safety net. Base R's `read.csv()` keeps the spaces and finds 91.

## The insight
> Invisible errors are the expensive ones. Clean the text before you count it.

## Connections
- **Builds on:** [[Four-Letter Alpha Code]]
- **Leads to:** [[str_trim() and str_extract()]], [[read_csv() and write_csv()]]

---
*Map:* [[MOC - Data Wrangling]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
