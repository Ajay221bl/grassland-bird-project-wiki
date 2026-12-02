---
title: "HO55 Data-Entry Fix"
type: atomic
tags:
  - atomic
  - wrangling
aliases:
  - "HO55"
description: "A mislabeled one-record \"round 3\" at HO55 was dropped so the real July 6 visit is kept."
---

**In one line:** One bad record would have thrown away a real visit; the audit caught it.

## What happened
HO55 had one record labeled round 3 on June 20, 2022: a single Chimney Swift fly-over, same day and observer as its round 2. Its real round 3 was July 6. Sorted by date, the [[First-Visit Rule]] would keep the June 20 record and discard July 6.

## The fix
The wrangling script drops that one record before the first-visit rule. HO55's all-species richness went from 10 to 12 (July 6 added Indigo Bunting and Common Yellowthroat). Focal richness stayed 2, wind and sky means unchanged, so focal results did not change.

## The insight
> Order matters. A correct rule applied to a wrong record gives a wrong answer confidently.

## Connections
- **Builds on:** [[First-Visit Rule]], [[Howell Tract]]
- **Leads to:** [[Sanity Check]], [[Project History]]

---
*Map:* [[MOC - Data Wrangling]] · [[Start Here]] · [[Presentation Q&A Cheat Sheet]]
