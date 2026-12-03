---
title: "HO55 Data-Entry Fix"
type: atomic
tags:
  - atomic
  - wrangling
aliases:
  - "HO55"
description: "A wrongly labeled \"round 3\" record at HO55 was removed so the real July 6 visit is kept."
---

**In plain words:** One bad record at point HO55 would have made the script throw away a real visit. The final audit caught it and fixed it.

## What happened
HO55 had one record labeled as round 3 on June 20, 2022: a single Chimney Swift flying over, on the same day and by the same observer as its round 2 visit. Its real round 3 visit was on July 6. Because the [[First-Visit Rule]] keeps the earliest visit per round, it would have kept the bogus June 20 record and thrown away July 6.

## The fix
The cleaning script drops that one record before applying the first-visit rule. HO55's all-species count went from 10 to 12 (the July 6 visit added Indigo Bunting and Common Yellowthroat). Its focal count stayed at 2 and its average wind and sky did not change, so the focal results did not change at all. The all-species numbers shifted slightly; all numbers in this wiki are the fixed ones.

## Related
- **Read first:** [[First-Visit Rule]], [[Howell Tract]]
- **Read next:** [[Sanity Check]], [[Project History]]

---
*Map:* [[MOC - Data Wrangling]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
