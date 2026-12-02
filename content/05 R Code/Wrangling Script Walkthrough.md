---
title: "Wrangling Script Walkthrough"
type: code
tags:
  - code
  - r-code
description: "Every line of GrasslandBirdRichness_Wrangling.R, shown with real line numbers and explained."
---

The wrangling script turns two raw files into [[ptClean]], one row per survey point. Read it alongside [[Data Pipeline]]. Line numbers match the final script in Final_Draft_Submission.


## Lines 1 to 17: header

```r title="Wrangling.R, lines 1 to 17" showLineNumbers{1}
###############################################################################
#### Grassland Bird Richness - Data Wrangling #################################
###############################################################################

# Purpose
# Build a clean dataset of grassland bird species richness from raw
# point-count detection records, join it to habitat covariates measured at
# each survey point, and keep the points with complete habitat data, for use
# in GrasslandBirdRichness_Analysis.R. Two versions are made: one row per
# point-visit (datClean, an intermediate step used for checks) and one row
# per point, combining its three visits (ptClean, used for the models).

# Citation
# Bird detection and habitat data: Roberts, Berry and DeGregorio (2025) USGS
# data release, https://doi.org/10.5066/P1IL2ZRC
# See README for full data provenance and the published study this dataset
# supports (Berry et al. 2026, Ecosphere).
```

| Line(s) | What it does, and why |
|:---|:---|
| 1 to 3 | A banner naming the script, in the style of Dr. Roberts' example project |
| 5 to 11 | Purpose: build richness per point from raw detections, join habitat, keep complete points. Two tables are made: `datClean` (one row per point-visit, for checks) and `ptClean` (one row per point, for the models) |
| 13 to 17 | Where the data come from: the USGS data release and the paper it supports |

## Lines 19 to 42: preparations

```r title="Wrangling.R, lines 19 to 42" showLineNumbers{19}
#=============================================================================
## Preparations

# If librarian package not installed, install it.
list.of.packages <- c("librarian")
new.packages <- list.of.packages[!(list.of.packages %in% installed.packages()[,"Package"])]
if(length(new.packages)) install.packages(new.packages)

# Loading librarian
require(librarian, quietly = TRUE)

# installing packages
shelf(tidyverse,
      here,
      lib = tempdir(),
      quiet = TRUE)

# Set some paths
DataPath <- "GrasslandBirdRichness_Data"

# The six focal grassland species from Berry et al. (2026), as 4-letter codes:
# Dickcissel, Northern Bobwhite, Eastern Meadowlark, Scissor-tailed
# Flycatcher, Eastern Kingbird, Loggerhead Shrike
focalSpecies <- c("DICK", "NOBO", "EAME", "STFL", "EAKI", "LOSH")
```

| Line(s) | What it does, and why |
|:---|:---|
| 23 to 25 | Check whether the librarian package is installed and install it if not. `installed.packages()[,"Package"]` lists installed packages; `!(... %in% ...)` finds missing ones; `if(length(new.packages))` installs only when something is missing |
| 28 | Load librarian |
| 31 to 34 | `shelf()` installs (if needed) and loads the tidyverse and here. `lib = tempdir()` puts any newly installed package in a temporary folder; `quiet = TRUE` reduces messages |
| 37 | `DataPath` holds the data folder's name, used to build file paths |
| 39 to 42 | `focalSpecies`: the six focal species codes, used later to count focal richness |

**Concepts in this section:** [[librarian and shelf()]] · [[Focal Species]]

## Lines 44 to 61: load and look at the data

```r title="Wrangling.R, lines 44 to 61" showLineNumbers{44}
#=============================================================================
## Load data

# Raw point-count detection data: one row per species detected at a given
# point, on a given date/survey round.
rawDat <-
  read_csv(here(DataPath, "SSP_AllBirdData_NewPointNums_NAOMIT.csv"))

# Habitat covariates: one row per survey point (PtNum).
habDat <-
  read_csv(here(DataPath, "FieldVeg50m_RemoteVeg_JUNMASK_forDataRelease.csv"))

#=============================================================================
## Wrangling bird data

# Let's explore the data
str(rawDat)
sort(unique(rawDat$PtNum))
```

| Line(s) | What it does, and why |
|:---|:---|
| 49 to 50 | Read the bird file into `rawDat`. `here(DataPath, "...csv")` joins the project folder, the data folder and the file name into a full path |
| 53 to 54 | Read the habitat file into `habDat` |
| 60 | `str()` shows the structure: the numbers of rows and columns and each column's type |
| 61 | List the point names, sorted, as a quick look at the codes |

**Concepts in this section:** [[here()]] · [[read_csv() and write_csv()]]

## Lines 63 to 72: clean the codes and add the property

```r title="Wrangling.R, lines 63 to 72" showLineNumbers{63}
# A few species and observer codes have stray spaces (" FISP", "EUST ",
# "EAL "), which would make R treat "FISP" and " FISP" as two different
# species. Trim them off. 
# Also pull the site/property code out of the point
# number (the letters at the start of PtNum, e.g. "BK1001" -> "BK").
rawDat <-
  rawDat %>%
  mutate(SpeciesCode = str_trim(SpeciesCode),
         Obs = str_trim(Obs),
         Site = str_extract(PtNum, "^[A-Za-z]+"))
```

| Line(s) | What it does, and why |
|:---|:---|
| 68 to 72 | `mutate()` changes three columns and saves the result back into `rawDat`. `str_trim()` removes spaces at both ends of `SpeciesCode` and `Obs` (a safety net, since `read_csv()` already trims by default; Section 2.6). `str_extract(PtNum, "^[A-Za-z]+")` pulls out the letters at the start of the point name: `^` means "start of the text", `[A-Za-z]` means "any letter" and `+` means "one or more", so "BK1001" becomes "BK" |

**Concepts in this section:** [[read_csv() and write_csv()]] · [[str_trim() and str_extract()]] · [[mutate()]] · [[Regular Expression]]

## Lines 74 to 84: keep birds detected on the ground

```r title="Wrangling.R, lines 74 to 84" showLineNumbers{74}
# Keep a species at a point-visit if at least one individual was counted on
# the ground, in any distance band. Birds that were ONLY flying over were not
# necessarily using the habitat there, so they don't count toward richness.
# (Filtering on FlyOver == 0 instead would wrongly drop 90 rows where a
# species was seen both on the ground and flying over.) coalesce() turns the
# one missing Dist_50 value into 0 so the sum still works.
groundDat <-
  rawDat %>%
  mutate(GroundCount = coalesce(Dist_50, 0) + coalesce(Dist_100, 0) +
           coalesce(Dist_400, 0)) %>%
  filter(GroundCount > 0)
```

| Line(s) | What it does, and why |
|:---|:---|
| 82 to 83 | `GroundCount` adds up the three distance bands. `coalesce(x, 0)` replaces a missing value with 0, because in R anything plus `NA` is `NA` |
| 84 | Keep records with at least one bird on the ground. This drops the 119 fly-over-only records but keeps the 90 records with birds both on the ground and flying over |

**Concepts in this section:** [[mutate()]] · [[filter()]] · [[replace_na() and coalesce()]] · [[Ground Count]] · [[Missing Value (NA)]]

## Lines 86 to 96: list every point-visit

```r title="Wrangling.R, lines 86 to 96" showLineNumbers{86}
# Every point-visit that happened, with its detection conditions. A
# "point-visit" is a unique combination of PtNum, Date, and Survey round.
# (Visits are combined to one row per point further down; the point is the
# sampling unit.) Wind and Sky are constant within a point-visit, so take
# the first value per group.
visitDat <-
  rawDat %>%
  group_by(PtNum, Site, Date, Survey) %>%
  summarize(Wind = first(Wind),
            Sky = first(Sky),
            .groups = "drop")
```

| Line(s) | What it does, and why |
|:---|:---|
| 91 to 96 | One row per point-visit. `group_by(PtNum, Site, Date, Survey)` forms one group per visit, and `summarize()` keeps that visit's wind and sky (`first()`, since they are the same on every record of a visit). It starts from `rawDat`, not `groundDat`, so a visit where every bird was a fly-over still appears. `.groups = "drop"` removes the grouping afterward |

**Concepts in this section:** [[group_by() and summarize()]] · [[n(), n_distinct() and first()]] · [[Ground Count]]

## Lines 98 to 119: richness per visit

```r title="Wrangling.R, lines 98 to 119" showLineNumbers{98}
# Summarize species richness per point-visit: all species, and the six
# focal grassland species only.
richnessSum <-
  groundDat %>%
  group_by(PtNum, Date, Survey) %>%
  summarize(Richness = n_distinct(SpeciesCode),
            FocalRichness = n_distinct(SpeciesCode[SpeciesCode %in% focalSpecies]),
            .groups = "drop")

# Join richness to the visit list. A visit where every bird was a fly-over
# has no row in richnessSum, so its richness is set to 0 instead of being
# dropped (it was still surveyed).
birdVisits <-
  left_join(visitDat, richnessSum, by = c("PtNum", "Date", "Survey")) %>%
  mutate(Richness = replace_na(Richness, 0),
         FocalRichness = replace_na(FocalRichness, 0),
         Date = as.Date(Date, format = "%m/%d/%Y"),
         Year = as.numeric(format(Date, "%Y")))

# Quick sanity check: 1,250 point-visits at 416 points.
nrow(birdVisits)
n_distinct(birdVisits$PtNum)
```

| Line(s) | What it does, and why |
|:---|:---|
| 100 to 105 | For each visit, `n_distinct(SpeciesCode)` counts the different species on the ground. For focal richness, `SpeciesCode[SpeciesCode %in% focalSpecies]` keeps only the focal codes before counting |
| 110 to 111 | `left_join()` keeps every visit in `visitDat` and adds its richness. A visit with no ground species has no match and gets `NA` |
| 112 to 113 | Replace those `NA` values with 0, because the visit was surveyed but had no ground species |
| 114 | Convert the date text ("6/20/2022") into a real date. `"%m/%d/%Y"` describes the text: month, day, four-digit year |
| 115 | Extract the year as a number |
| 117 to 119 | Sanity check: 1,250 point-visits at 416 points |

**Concepts in this section:** [[mutate()]] · [[replace_na() and coalesce()]] · [[group_by() and summarize()]] · [[n(), n_distinct() and first()]] · [[left_join()]] · [[distinct()]] · [[as.Date()]] · [[Ground Count]] · [[Sanity Check]] · [[Focal Species]] · [[Missing Value (NA)]]

## Lines 121 to 145: the habitat data

```r title="Wrangling.R, lines 121 to 145" showLineNumbers{121}
#=============================================================================
## Wrangling habitat data

# Rename the spatial covariance columns. Names that start with a number
# (e.g. 30m_PFG_TRE_27W_22) need backticks in R, so giving them simple names.
# These are the spatial covariance between perennial forb/grass cover and
# tree cover (2022 Rangeland Analysis Platform imagery, 30-m pixels) in
# moving windows of 3x3 pixels (0.81 ha), 9x9 (7.29 ha) and 27x27 (65.61 ha).
# Then build tree cover (woodland + forest) and scrub cover within 50 m of
# the point. The field vegetation columns (ROBEL_AVG, DENS_NO101, DENS_101,
# DBH_AVG) are missing at 112 to 224 points, mostly roadside points, so they
# are not used.
habClean <-
  habDat %>%
  rename(SpCov3 = `30m_PFG_TRE_3W_22`,
         SpCov9 = `30m_PFG_TRE_9W_22`,
         SpCov27 = `30m_PFG_TRE_27W_22`) %>%
  mutate(Tree50 = WD50 + FO50,
         Scrub50 = SC50) %>%
  select(PtNum, Roadside, latitude, longitude,
         SpCov3, SpCov9, SpCov27, Tree50, Scrub50)

# How many points are missing each habitat covariate? (Spatial covariance
# is missing where flooded pixels were masked out.)
colSums(is.na(habClean))
```

| Line(s) | What it does, and why |
|:---|:---|
| 135 to 137 | Rename the three spatial covariance columns. Their original names start with a number, which R only accepts inside backticks, so they get short names |
| 138 to 139 | Build `Tree50` (woodland + forest) and `Scrub50` (scrub) within 50 m |
| 140 to 141 | Keep only the columns needed |
| 145 | Count missing values per column: 39 for each spatial covariance column and 2 for tree and scrub cover |

**Concepts in this section:** [[mutate()]] · [[select() and rename()]] · [[Tree Cover]] · [[Spatial Covariance]]

## Lines 147 to 175: join, keep complete points, standardize

```r title="Wrangling.R, lines 147 to 175" showLineNumbers{147}
#=============================================================================
## Join bird and habitat data

# Join by point, then keep only points with complete habitat data. Every
# model must be fit to the same rows, or AIC comparisons are meaningless.
datClean <-
  left_join(birdVisits, habClean, by = "PtNum") %>%
  filter(!is.na(SpCov3), !is.na(SpCov9), !is.na(SpCov27),
         !is.na(Tree50), !is.na(Scrub50))

# Standardize the habitat covariates (subtract the mean, divide by the
# standard deviation) so their effects are on the same scale and can be
# compared. The standardized versions end in "_z".
datClean <-
  datClean %>%
  mutate(across(c(SpCov3, SpCov9, SpCov27, Tree50, Scrub50),
                ~ as.numeric(scale(.x)),
                .names = "{.col}_z"),
         Site = factor(Site),
         Survey = factor(Survey))

# Quick sanity check: should be 1,130 point-visits at 376 points, with no
# missing values.
nrow(datClean)
n_distinct(datClean$PtNum)
datClean %>%
  group_by(Site) %>%
  summarize(Points = n_distinct(PtNum), Visits = n())
colSums(is.na(datClean))
```

| Line(s) | What it does, and why |
|:---|:---|
| 152 to 153 | Join the habitat values to every visit, matching on `PtNum` |
| 154 to 155 | Keep only rows where all five habitat covariates are present, so every model uses the same 376 points (Section 5.11) |
| 160 to 164 | Standardize the five habitat columns. `across()` applies the same function to each; `~ as.numeric(scale(.x))` is a short way to write a function, where `.x` stands for each column in turn; `scale()` subtracts the mean and divides by the SD; `as.numeric()` turns its output into a plain vector; `.names = "{.col}_z"` names the new columns, for example `Tree50_z` |
| 165 to 166 | Make `Site` and `Survey` factors (categories) |
| 168 to 175 | Sanity checks: 1,130 visits at 376 points, points and visits per property, and no missing values |

> [!warning] Watch out
> The `~` in line 163 is not a model formula. Inside `across()`, `~ something(.x)` is shorthand for "a function of .x". The same symbol means "is explained by" in a model formula and "is distributed as" in statistical notation. Context tells you which.

**Concepts in this section:** [[mutate()]] · [[filter()]] · [[group_by() and summarize()]] · [[n(), n_distinct() and first()]] · [[left_join()]] · [[distinct()]] · [[across()]] · [[scale()]] · [[Standardization (z-score)]] · [[Sanity Check]] · [[Tree Cover]] · [[Categorical Variable (Factor)]] · [[Writing Functions]]

## Lines 177 to 201: exactly three visits per point

```r title="Wrangling.R, lines 177 to 201" showLineNumbers{177}
#=============================================================================
## Combine visits to one row per point

# The models use one row per point, not one row per visit. Visits to the
# same point are not independent, and combining them removes that problem
# so a random intercept for Site can handle the more important one: points
# on the same property are more alike than points on different properties.

# Use the same survey effort at every point: three visits, one per survey
# round. Two points had an extra visit:
# - DC67 was surveyed twice in round 1 (June 7 and 8, 2022). Keep the first
#   visit of each survey round (by date).
# - HO55 has one extra record labeled round 3 on June 20, 2022: a single
#   fly-over, on the same day and by the same observer as its round 2 visit.
#   Its real round 3 visit was on July 6, 2022. This looks like a data-entry
#   error, so drop that record first; otherwise the "first visit" rule
#   would keep it and lose the July 6 visit.
ptVisits <-
  datClean %>%
  filter(!(PtNum == "HO55" & Date == as.Date("2022-06-20") & Survey == "3")) %>%
  arrange(PtNum, Date) %>%
  distinct(PtNum, Survey, .keep_all = TRUE)

# Check: every point should now have exactly 3 visits
table(table(ptVisits$PtNum))
```

| Line(s) | What it does, and why |
|:---|:---|
| 180 to 193 | Comments explaining why visits are combined, and the two points with an extra visit (DC67 and HO55; Section 2.6) |
| 196 | Drop the single mislabeled HO55 record. The condition inside `!( )` is TRUE only for the row that matches all three parts (`&` means AND), so `filter()` removes exactly that row |
| 197 | Sort each point's visits by date |
| 198 | `distinct(PtNum, Survey, .keep_all = TRUE)` keeps the first row for each point and round, which after sorting is the earliest visit of the round. This is the "first visit" rule; for DC67 it keeps June 7. `.keep_all = TRUE` keeps all the other columns |
| 201 | `table(table(...))`: the inner `table()` counts visits per point, and the outer one counts how many points have each number of visits. The output "3: 376" confirms that every point has exactly three |

**Concepts in this section:** [[filter()]] · [[distinct()]] · [[arrange()]] · [[table()]] · [[as.Date()]] · [[Ground Count]] · [[HO55 Data-Entry Fix]] · [[First-Visit Rule]] · [[Random Intercept]]

## Lines 203 to 231: cumulative richness and one row per point

```r title="Wrangling.R, lines 203 to 231" showLineNumbers{203}
# Cumulative richness: the number of different species counted on the
# ground at the point across its three visits (all species, and the six
# focal species). groundDat still has text dates, so convert them to dates
# (and Survey to text on both sides) before matching to the kept visits.
ptRichness <-
  groundDat %>%
  mutate(Date = as.Date(Date, format = "%m/%d/%Y"),
         Survey = as.character(Survey)) %>%
  semi_join(ptVisits %>% mutate(Survey = as.character(Survey)),
            by = c("PtNum", "Date", "Survey")) %>%
  group_by(PtNum) %>%
  summarize(CumRichness = n_distinct(SpeciesCode),
            CumFocalRichness = n_distinct(SpeciesCode[SpeciesCode %in% focalSpecies]),
            .groups = "drop")

# One row per point: average wind and sky over the three visits (detection
# conditions), plus the habitat covariates, which don't change between
# visits. A point with no focal species gets 0.
ptClean <-
  ptVisits %>%
  group_by(PtNum, Site, Year, Roadside, latitude, longitude,
           SpCov3, SpCov9, SpCov27, Tree50, Scrub50) %>%
  summarize(nVisits = n(),
            WindMean = mean(Wind),
            SkyMean = mean(Sky),
            .groups = "drop") %>%
  left_join(ptRichness, by = "PtNum") %>%
  mutate(CumRichness = replace_na(CumRichness, 0),
         CumFocalRichness = replace_na(CumFocalRichness, 0))
```

| Line(s) | What it does, and why |
|:---|:---|
| 208 to 210 | Start again from the ground records. Their dates are still text and their survey round a number, so convert both to match `ptVisits` |
| 211 to 212 | `semi_join()` keeps only the ground records that belong to a kept visit (matching point, date and round) without adding any columns |
| 213 to 216 | For each point, count the different species across its kept visits (`CumRichness`) and the different focal species (`CumFocalRichness`) |
| 221 to 228 | One row per point. Grouping by `PtNum` *and* by columns that never change within a point (site, year, roadside, coordinates, raw habitat) is a trick to keep those columns, since `summarize()` keeps only grouping columns and new summaries. It records the number of visits and the mean wind and sky |
| 229 to 231 | Add the cumulative richness and replace any missing value with 0 (a safety step; every point here had at least 3 species) |

**Concepts in this section:** [[mutate()]] · [[replace_na() and coalesce()]] · [[group_by() and summarize()]] · [[n(), n_distinct() and first()]] · [[left_join()]] · [[semi_join()]] · [[distinct()]] · [[as.Date()]] · [[Ground Count]] · [[Tree Cover]] · [[Cumulative Richness]] · [[Focal Species]]

## Lines 233 to 248: standardize across points and check

```r title="Wrangling.R, lines 233 to 248" showLineNumbers{233}
# Standardize the habitat covariates again, now across points (each point
# counts once).
ptClean <-
  ptClean %>%
  mutate(across(c(SpCov3, SpCov9, SpCov27, Tree50, Scrub50),
                ~ as.numeric(scale(.x)),
                .names = "{.col}_z"))

# Quick sanity check: should be 376 points, 3 visits each, no missing values.
nrow(ptClean)
ptClean %>%
  group_by(Site) %>%
  summarize(Points = n(),
            MeanRichness = mean(CumRichness),
            MeanFocal = mean(CumFocalRichness))
colSums(is.na(ptClean))
```

| Line(s) | What it does, and why |
|:---|:---|
| 235 to 239 | Standardize the habitat covariates again, now across the 376 points, so each point counts once. These `_z` columns are the ones the models use |
| 242 to 248 | Sanity checks: 376 rows, points and mean richness per property, and no missing values |

**Concepts in this section:** [[mutate()]] · [[group_by() and summarize()]] · [[across()]] · [[scale()]] · [[Standardization (z-score)]] · [[Sanity Check]] · [[Tree Cover]] · [[Cumulative Richness]]


---
*Map:* [[MOC - R Code]] · [[Full Wrangling Script]] · [[Full Analysis Script]] · [[Start Here]]
