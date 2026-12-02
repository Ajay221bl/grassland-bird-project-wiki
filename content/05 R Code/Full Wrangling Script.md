---
title: "Full Wrangling Script"
type: code
tags:
  - code
  - r-code
description: "The complete final GrasslandBirdRichness_Wrangling.R, exactly as submitted (with the HO55 fix)."
---

The complete `GrasslandBirdRichness_Wrangling.R` from Final_Draft_Submission/GrasslandBirdRichness, 248 lines. For the line-by-line explanation see [[Wrangling Script Walkthrough]].

```r title="GrasslandBirdRichness_Wrangling.R" showLineNumbers
###############################################################################
##### Grassland Bird Richness - Data Wrangling #################################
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

---
*Map:* [[MOC - R Code]] · [[Full Wrangling Script]] · [[Full Analysis Script]] · [[Start Here]]
