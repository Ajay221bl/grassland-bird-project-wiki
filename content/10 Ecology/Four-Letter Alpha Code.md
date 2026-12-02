---
title: "Four-Letter Alpha Code"
type: atomic
tags:
  - atomic
  - ecology
aliases:
  - "Alpha code"
  - "Species code"
  - "SpeciesCode"
description: "A four-letter abbreviation for a bird species, such as DICK for Dickcissel."
---

**In one line:** Field biologists write birds as four-letter codes.

## From first principles
Writing "Northern Bobwhite" two hundred times a morning is slow. So ornithologists use alpha codes built from the name: first letters of each word, NOBO. Each code stands for exactly one species. To a computer, a code is just text, so the text must be exact.

## In this project
The column `SpeciesCode` holds these codes. Two codes in the raw file had stray spaces, " FISP" and "EUST ", so the raw file showed 91 codes for 89 species. See [[Stray Spaces in Codes]].

## Connections
- **Builds on:** [[Species and Scientific Names]]
- **Leads to:** [[Stray Spaces in Codes]], [[str_trim() and str_extract()]]

---
*Map:* [[MOC - Ecology and Birds]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
