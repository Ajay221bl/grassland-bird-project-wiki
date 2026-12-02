---
title: "How to Run the Project"
type: code
tags:
  - code
  - r-code
description: "The project folder, how here() finds files, how to run the scripts and what to check."
---

See also [[RProject]], [[here()]] and [[Reproducibility]].


Your project copies the structure of Dr. Roberts' example project.

```text
GrasslandBirdRichness/
├── GrasslandBirdRichness.Rproj          <- open this first
├── GrasslandBirdRichness_Wrangling.R    <- builds ptClean from the raw data
├── GrasslandBirdRichness_Analysis.R     <- sources the wrangling script, fits and checks the models
├── README_for_GrasslandBirdSpeciesRichness.txt   <- data dictionary and file list
├── GrasslandBirdRichness_Data/          <- the two raw CSV files
├── GrasslandBirdRichness_Results/       <- 11 output files, made by the analysis script
└── GrasslandBirdRichness_Figures/       <- 5 PNG figures, made by the analysis script
```

The `.Rproj` file tells RStudio "this folder is the project". The `here()` function then builds file paths starting from that folder, for example `here("GrasslandBirdRichness_Data", "SSP_AllBirdData_NewPointNums_NAOMIT.csv")`. Because no path mentions your Mac's folders, the code runs unchanged on Dr. Roberts' computer. If you open a script without opening the `.Rproj`, `here()` may start from the wrong folder and the data files will not be found.



1. In Finder, open Final_Draft_Submission/GrasslandBirdRichness and double-click **GrasslandBirdRichness.Rproj**. RStudio opens with the project folder set.
2. In the Files pane, open **GrasslandBirdRichness_Analysis.R**.
3. Click **Source** (or press Cmd + Shift + S). The analysis script runs the wrangling script itself. The whole run takes about a minute; the first run can take longer if packages need installing.
4. Check the console for the sanity checks: 1,250 visits at 416 points, then 1,130 visits at 376 points, "3: 376" from the visit table, and 376 rows in `ptClean` with no missing values.
5. Open ModelConvergence.csv and confirm that every `Singular` is FALSE and every message is empty.
6. Compare the results files with the numbers in this guide and in the paper. With `set.seed(580)`, a re-run gives the same numbers.

**Common problems and fixes.**

| Message or symptom | Likely cause | Fix |
|:---|:---|:---|
| A file "does not exist" in the data folder | The script was opened without the `.Rproj`, so `here()` starts in the wrong folder | Close RStudio, open the `.Rproj`, run again |
| `could not find function "shelf"` | librarian could not be installed (no internet) | Connect to the internet, or run `install.packages("librarian")` |
| A package fails to install | No internet, or an old R version | Update R, then install the package by hand with `install.packages()` |
| Many messages about column types when reading the CSVs | Normal `read_csv()` messages | Nothing to fix |
| Convergence warnings in the console | The optimizer had trouble | Check ModelConvergence.csv; in the final run there were none |

> [!question]- Check yourself
> In `fitCandidates()`, why is the formula built as text with `paste()` and then turned into a formula with `as.formula()`, instead of writing eight `glmer()` calls by hand?

> [!question]- Check yourself
> Line 198 keeps the *first* visit of each round. Why must line 196 come before line 198 rather than after it?

---
*Map:* [[MOC - R Code]] · [[Full Wrangling Script]] · [[Full Analysis Script]] · [[Start Here]]
