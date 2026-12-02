---
title: "Analysis Script Walkthrough"
type: code
tags:
  - code
  - r-code
description: "Every line of GrasslandBirdRichness_Analysis.R, shown with real line numbers and explained."
---

The analysis script sources the wrangling script, fits the 16 models, ranks them by [[AICc]], checks the winners and makes every results file and figure. Line numbers match the final script.


## Lines 1 to 26: header

```r title="Analysis.R, lines 1 to 26" showLineNumbers{1}
###############################################################################
########## Grassland Bird Richness - Analysis #################################
###############################################################################

# Purpose
# Test whether grassland bird species richness at a survey point is
# explained by the habitat around the point, and how much of the difference
# among five Arkansas properties that habitat accounts for. Richness is the
# number of species detected at a point across its three visits. Every model
# has a random intercept for Site (property), because points on the same
# property are likely more alike than points on different properties, and
# controls for weather-related detectability (mean Wind, mean Sky). The same
# candidate models are fit to two responses: all-species richness and focal
# grassland species richness.

# Changes since the Project Report (following Dr. Roberts' feedback)
# - Visits are combined to one row per point, and Site is a random intercept
#   (instead of a random intercept for point).
# - All candidate models are written down and fit at once, then compared one
#   time (no stepwise choice of the best habitat model first).
# - Models are ranked by AICc instead of AIC.
# - The script records whether each model converged.

# Citation
# See README. Builds on Berry, DeGregorio, Uden, and Roberts (2026, Ecosphere)
# and the USGS data release by Roberts, Berry, and DeGregorio (2025).
```

| Line(s) | What it does, and why |
|:---|:---|
| 5 to 14 | Purpose: the question, the two responses, and the model structure (random intercept for property, mean wind and sky) |
| 16 to 22 | The changes made after Dr. Roberts' feedback on the Project Report (Part 11) |
| 24 to 26 | Citation pointer |

**Concepts in this section:** [[Focal Species]] · [[model.sel()]] · [[Random Intercept]]

## Lines 28 to 66: preparations

```r title="Analysis.R, lines 28 to 66" showLineNumbers{28}
#=============================================================================
## Preparations

# If librarian package not installed, install it.
list.of.packages <- c("librarian")
new.packages <- list.of.packages[!(list.of.packages %in% installed.packages()[,"Package"])]
if(length(new.packages)) install.packages(new.packages)

# Load librarian ...
require(librarian, quietly = TRUE)

# .. and then install packages
shelf(tidyverse,
      lme4,
      MuMIn,
      performance,
      DHARMa,
      glmmTMB,
      here,
      lib = tempdir(),
      quiet = TRUE)

# Set the random seed so anything random (DHARMa's simulated residuals, the
# jittered points in the plots) comes out the same every time.
set.seed(580)

# Set some paths
DataPath <- "GrasslandBirdRichness_Data"
ResultsPath <- "GrasslandBirdRichness_Results"
FiguresPath <- "GrasslandBirdRichness_Figures"

# Make the Results and Figures folders if they don't exist yet (write_csv()
# and ggsave() can't create folders on their own).
dir.create(here(ResultsPath), showWarnings = FALSE)
dir.create(here(FiguresPath), showWarnings = FALSE)

# Source the data wrangling script. This creates ptClean: one row per
# point, 376 points with complete habitat data, three visits each.
source(here("GrasslandBirdRichness_Wrangling.R"))
```

| Line(s) | What it does, and why |
|:---|:---|
| 32 to 37 | Install librarian if needed, then load it (as in the wrangling script) |
| 40 to 48 | Install if needed and load the packages: tidyverse (data handling, plots), lme4 (`glmer()`), MuMIn (`model.sel()`, AICc), performance (`check_overdispersion()`), DHARMa (simulated residuals, Moran's I), glmmTMB (generalized Poisson) and here (file paths) |
| 52 | `set.seed(580)` fixes R's random number generator, so DHARMa's simulations and the jittered plot points come out the same on every run |
| 55 to 57 | Folder names |
| 61 to 62 | Create the Results and Figures folders if they do not exist; `showWarnings = FALSE` stays quiet if they do |
| 66 | `source()` runs the whole wrangling script, which creates `ptClean` |

**Concepts in this section:** [[librarian and shelf()]] · [[here()]] · [[read_csv() and write_csv()]] · [[source()]] · [[Random Seed]] · [[dir.create()]] · [[lme4 and glmer()]] · [[model.sel()]] · [[check_overdispersion()]] · [[DHARMa Functions]] · [[Moran's I]] · [[glmmTMB]] · [[ggsave()]]

## Lines 68 to 112: data exploration

```r title="Analysis.R, lines 68 to 112" showLineNumbers{68}
#=============================================================================
## Data exploration

# Check data structure
str(ptClean)

# How many points per site?
table(ptClean$Site)

# Histograms - richness is discrete, positive counts.
hist(ptClean$CumRichness,
     main = "All-species richness per point (3 visits)",
     xlab = "Richness")
hist(ptClean$CumFocalRichness,
     main = "Focal species richness per point (3 visits)",
     xlab = "Focal richness")

# Mean and variance of richness by site - checking whether a Poisson
# error distribution (mean ~ variance) is reasonable here.
siteSummary <-
  ptClean %>%
  group_by(Site) %>%
  summarize(n = n(),
            Mean = mean(CumRichness),
            Variance = var(CumRichness),
            Ratio = Variance / Mean,
            FocalMean = mean(CumFocalRichness),
            FocalVariance = var(CumFocalRichness),
            FocalRatio = FocalVariance / FocalMean)
siteSummary
write_csv(siteSummary, here(ResultsPath, "RichnessBySite_Summary.csv"))
# Ratios below 1 at most sites mean there is no overdispersion, so a Poisson
# GLMM is reasonable (no need to jump straight to negative binomial).

# Correlation among the habitat covariates (Spearman, one value per point).
# The three spatial covariance scales are correlated with each other, which
# is why no model has more than one scale (to avoid collinearity).
habCor <-
  ptClean %>%
  select(SpCov3, SpCov9, SpCov27, Tree50, Scrub50) %>%
  cor(method = "spearman") %>%
  round(2)
habCor
write_csv(habCor %>% as.data.frame() %>% rownames_to_column("Covariate"),
          here(ResultsPath, "HabitatCorrelations_Spearman.csv"))
```

| Line(s) | What it does, and why |
|:---|:---|
| 72 | Structure of `ptClean` |
| 75 | Points per property |
| 78 to 83 | Histograms of the two responses. They appear in RStudio's Plots pane and are not saved |
| 87 to 98 | `siteSummary`: for each property, the number of points and the mean, variance and variance-to-mean ratio of both responses. Printed and saved as RichnessBySite_Summary.csv |
| 99 to 100 | Why those ratios matter: values below 1 mean no overdispersion |
| 105 to 112 | `habCor`: Spearman correlations among the five habitat covariates (`cor(method = "spearman")`), rounded to two decimals, printed and saved as HabitatCorrelations_Spearman.csv. `rownames_to_column("Covariate")` keeps the row labels in the file |

**Concepts in this section:** [[here()]] · [[read_csv() and write_csv()]] · [[group_by() and summarize()]] · [[table()]] · [[Tree Cover]] · [[Spatial Covariance]] · [[Cumulative Richness]] · [[Spearman's Rank Correlation]] · [[Dispersion Ratio]] · [[rownames_to_column()]]

## Lines 114 to 156: the candidate models

```r title="Analysis.R, lines 114 to 156" showLineNumbers{114}
#=============================================================================
## Model selection

# Candidate models. Every model has mean Wind and mean Sky (weather-related
# detectability) and a random intercept for Site (points on the same
# property are not independent). All eight are fit together and compared
# once with AICc.
#   M0: weather and site only (null)
#   M1: local cover only - tree and scrub cover within 50 m
#   M2a/b/c: spatial covariance only, at one window size: 3x3 pixels
#            (0.81 ha), 9x9 (7.29 ha) or 27x27 (65.61 ha)
#   M3a/b/c: spatial covariance at one window size + tree and scrub cover
habTerms <-
  c(M0_Null          = "",
    M1_Cover         = "Tree50_z + Scrub50_z +",
    M2a_SpCov0.81ha  = "SpCov3_z +",
    M2b_SpCov7.29ha  = "SpCov9_z +",
    M2c_SpCov65.61ha = "SpCov27_z +",
    M3a_Hab0.81ha    = "SpCov3_z + Tree50_z + Scrub50_z +",
    M3b_Hab7.29ha    = "SpCov9_z + Tree50_z + Scrub50_z +",
    M3c_Hab65.61ha   = "SpCov27_z + Tree50_z + Scrub50_z +")

# A function that fits the whole candidate set for one response variable,
# so the same models can be fit to both responses.
fitCandidates <- function(response) {

  # Model formulas, written as text
  mods <- paste(response, "~", habTerms, "WindMean + SkyMean + (1|Site)")
  names(mods) <- names(habTerms)

  # Fit the models! (Poisson GLMMs.) The "bobyqa" optimizer is a more
  # reliable search method than the default.
  fits <-
    lapply(mods, function(f) glmer(as.formula(f), family = "poisson", data = ptClean,
                                   control = glmerControl(optimizer = "bobyqa")))
  names(fits) <- names(mods)

  return(fits)
}

# Fit the candidate set for each response
fitsRich <- fitCandidates("CumRichness")
fitsFocal <- fitCandidates("CumFocalRichness")
```

| Line(s) | What it does, and why |
|:---|:---|
| 117 to 125 | Comments listing the eight models |
| 126 to 134 | `habTerms`: a named vector holding the habitat part of each model's formula. Each ends in "+" so the shared terms can be added after it; M0's is empty |
| 138 to 152 | `fitCandidates()` fits the whole set for one response. Line 141 pastes the response, "~", each habitat part and "WindMean + SkyMean + (1\|Site)" into eight formulas at once (for M1 and all species: `CumRichness ~ Tree50_z + Scrub50_z + WindMean + SkyMean + (1\|Site)`). Lines 146 to 148 fit each formula with `glmer()`: Poisson family, data `ptClean`, bobyqa optimizer. The result is a named list of eight fitted models |
| 155 to 156 | Fit the eight models for each response: 16 models in all |

> [!tip] Key idea
> Lines 126 to 156 are where Dr. Roberts' "no stepwise selection" fix lives. All eight models are written down in one place and fitted by the same function, so none of them is built from the results of another.

**Concepts in this section:** [[Tree Cover]] · [[Spatial Covariance]] · [[Cumulative Richness]] · [[lme4 and glmer()]] · [[bobyqa]] · [[paste() and as.formula()]] · [[Candidate Model Set]] · [[model.sel()]] · [[Random Intercept]] · [[lapply() and sapply()]] · [[Writing Functions]]

## Lines 158 to 173: did every model converge?

```r title="Analysis.R, lines 158 to 173" showLineNumbers{158}
# Did every model converge? A "singular" fit means a variance was estimated
# at exactly zero, and any convergence message means the optimizer did not
# settle on a solution. Both columns should be FALSE / empty.
convCheck <- function(fits, response) {
  tibble(Model = names(fits),
         Response = response,
         Singular = sapply(fits, isSingular),
         ConvergenceMessage = sapply(fits, function(m) {
           msg <- m@optinfo$conv$lme4$messages
           if (is.null(msg)) "" else paste(msg, collapse = "; ")
         }))
}
convergence <- bind_rows(convCheck(fitsRich, "All species"),
                         convCheck(fitsFocal, "Focal species"))
convergence
write_csv(convergence, here(ResultsPath, "ModelConvergence.csv"))
```

| Line(s) | What it does, and why |
|:---|:---|
| 161 to 169 | `convCheck()` makes a small table for a list of models: `isSingular()` is TRUE if a variance was estimated at a boundary such as zero, and `m@optinfo$conv$lme4$messages` holds any convergence warnings (`@` reaches inside a fitted lme4 object). An empty message means none |
| 170 to 173 | Combine both responses, print, and save as ModelConvergence.csv |

**Concepts in this section:** [[here()]] · [[read_csv() and write_csv()]] · [[paste() and as.formula()]] · [[Singular Fit]] · [[bind_rows()]] · [[lapply() and sapply()]] · [[Writing Functions]]

## Lines 175 to 192: model selection

```r title="Analysis.R, lines 175 to 192" showLineNumbers{175}
# Model selection tables (ranked by AICc, which corrects AIC for sample
# size; lowest AICc = best supported)
selRich <- model.sel(fitsRich, rank = "AICc")
selRich
selFocal <- model.sel(fitsFocal, rank = "AICc")
selFocal

# Save the model selection tables (keep the model names as a column)
write_csv(selRich %>% as.data.frame() %>% rownames_to_column("Model"),
          here(ResultsPath, "ModelSelection_Richness.csv"))
write_csv(selFocal %>% as.data.frame() %>% rownames_to_column("Model"),
          here(ResultsPath, "ModelSelection_FocalRichness.csv"))

# Pull out the top-ranked model for each response
topRich <- fitsRich[[rownames(selRich)[1]]]
topFocal <- fitsFocal[[rownames(selFocal)[1]]]
summary(topRich)
summary(topFocal)
```

| Line(s) | What it does, and why |
|:---|:---|
| 177 to 180 | `model.sel(..., rank = "AICc")` from MuMIn builds the model selection table, sorted by AICc, with each model's coefficients, `df` (K), `logLik`, `AICc`, `delta` and `weight` |
| 183 to 186 | Save both tables, turning the row names (model names) into a `Model` column |
| 189 to 190 | `rownames(selRich)[1]` is the name of the best model; `fitsRich[[...]]` takes that model from the list |
| 191 to 192 | Print the full summaries of the two best models |

**Concepts in this section:** [[here()]] · [[read_csv() and write_csv()]] · [[model.sel()]] · [[rownames_to_column()]]

## Lines 194 to 226: diagnostics

```r title="Analysis.R, lines 194 to 226" showLineNumbers{194}
#=============================================================================
## Model diagnostics

# Overdispersion check. If the dispersion ratio is well above 1, refit the
# models as negative binomial (glmer.nb() or glmmTMB) instead of Poisson.
odRich <- check_overdispersion(topRich)
odFocal <- check_overdispersion(topFocal)
odRich
odFocal

# DHARMa simulated residuals. For a good model, these residuals are
# uniform (flat) and the QQ plot follows the line.
simRich <- simulateResiduals(fittedModel = topRich, n = 250)
simFocal <- simulateResiduals(fittedModel = topFocal, n = 250)
dispRich <- testDispersion(simRich)
dispFocal <- testDispersion(simFocal)
dispRich
dispFocal

png(here(FiguresPath, "DHARMa_Residuals_Richness.png"), width = 8, height = 4.5, units = "in", res = 300)
plot(simRich)
dev.off()
png(here(FiguresPath, "DHARMa_Residuals_FocalRichness.png"), width = 8, height = 4.5, units = "in", res = 300)
plot(simFocal)
dev.off()

# Spatial autocorrelation check. There is now one row (and one residual)
# per point, so the residuals can be tested with Moran's I directly, using
# each point's coordinates.
moranRich <- testSpatialAutocorrelation(simRich, x = ptClean$longitude, y = ptClean$latitude)
moranFocal <- testSpatialAutocorrelation(simFocal, x = ptClean$longitude, y = ptClean$latitude)
moranRich
moranFocal
```

| Line(s) | What it does, and why |
|:---|:---|
| 199 to 202 | `check_overdispersion()` (performance) on each best model, saved as `odRich` and `odFocal` and printed |
| 206 to 207 | `simulateResiduals(n = 250)`: DHARMa's scaled residuals from 250 simulations (Section 6.5) |
| 208 to 211 | `testDispersion()`: DHARMa's dispersion test |
| 213 to 218 | `png()` opens an image file 8 × 4.5 inches at 300 dots per inch, `plot()` draws DHARMa's two-panel plot into it, and `dev.off()` closes and saves it |
| 223 to 226 | `testSpatialAutocorrelation()`: Moran's I of the scaled residuals with inverse-distance weights, using longitude as x and latitude as y. This works because `ptClean` has one row per point in the same order as the residuals |

**Concepts in this section:** [[here()]] · [[check_overdispersion()]] · [[DHARMa Functions]] · [[Moran's I]] · [[glmmTMB]] · [[png() and dev.off()]]

## Lines 228 to 262: the generalized Poisson sensitivity check

```r title="Analysis.R, lines 228 to 262" showLineNumbers{228}
# Sensitivity check for underdispersion. The Poisson models are
# underdispersed (dispersion ratio below 1), which makes their confidence
# intervals wider than necessary. A generalized Poisson distribution can
# handle under- or overdispersion. Refit the same eight models with it
# (glmmTMB) and check whether the AICc ranking changes.
fitCandidatesGP <- function(response) {
  mods <- paste(response, "~", habTerms, "WindMean + SkyMean + (1|Site)")
  names(mods) <- names(habTerms)
  fits <- lapply(mods, function(f) glmmTMB(as.formula(f), family = genpois(), data = ptClean))
  names(fits) <- names(mods)
  return(fits)
}
fitsRichGP <- fitCandidatesGP("CumRichness")
fitsFocalGP <- fitCandidatesGP("CumFocalRichness")

# Did the generalized Poisson models converge? (pdHess = TRUE means yes.)
sapply(fitsRichGP, function(m) m$sdr$pdHess)
sapply(fitsFocalGP, function(m) m$sdr$pdHess)

selRichGP <- model.sel(fitsRichGP, rank = "AICc")
selRichGP
selFocalGP <- model.sel(fitsFocalGP, rank = "AICc")
selFocalGP

# Dispersion parameter of the top generalized Poisson models (sigma below 1
# would mean underdispersion is being modeled)
sigma(fitsRichGP[[rownames(selRichGP)[1]]])
sigma(fitsFocalGP[[rownames(selFocalGP)[1]]])

write_csv(bind_rows(selRichGP %>% as.data.frame() %>% rownames_to_column("Model") %>%
                      mutate(Response = "All species"),
                    selFocalGP %>% as.data.frame() %>% rownames_to_column("Model") %>%
                      mutate(Response = "Focal species")) %>%
            select(Response, Model, df, logLik, AICc, delta, weight),
          here(ResultsPath, "ModelSelection_GenPoisson_Sensitivity.csv"))
```

| Line(s) | What it does, and why |
|:---|:---|
| 233 to 239 | `fitCandidatesGP()`: the same eight formulas, fitted with `glmmTMB(family = genpois())` |
| 240 to 241 | Fit them for both responses |
| 244 to 245 | Print whether each fit's Hessian is positive definite (`pdHess` TRUE means a clean fit) |
| 247 to 250 | AICc tables for the generalized Poisson models |
| 254 to 255 | `sigma()` gives the dispersion index of each best generalized Poisson model; below 1 means underdispersion |
| 257 to 262 | Save both tables in one file with a `Response` column, keeping `Model`, `df`, `logLik`, `AICc`, `delta` and `weight` |

**Concepts in this section:** [[here()]] · [[read_csv() and write_csv()]] · [[mutate()]] · [[Cumulative Richness]] · [[paste() and as.formula()]] · [[Candidate Model Set]] · [[model.sel()]] · [[glmmTMB]] · [[Hessian]] · [[rownames_to_column()]] · [[bind_rows()]] · [[lapply() and sapply()]] · [[Writing Functions]]

## Lines 264 to 288: the diagnostics table

```r title="Analysis.R, lines 264 to 288" showLineNumbers{264}
# Save the diagnostics of the top models in one table, so the numbers
# reported in the paper are in a file and not only in the console.
# getNum() pulls one number out of a test result (NA if it is not there).
getNum <- function(x, name) {
  v <- tryCatch(x[[name]], error = function(e) NULL)
  if (is.null(v)) NA_real_ else as.numeric(v)[1]
}
diagnostics <-
  tibble(Response = c("All species", "Focal species"),
         TopModel = c(rownames(selRich)[1], rownames(selFocal)[1]),
         DispersionRatio = c(getNum(odRich, "dispersion_ratio"),
                             getNum(odFocal, "dispersion_ratio")),
         Dispersion_p = c(getNum(odRich, "p_value"), getNum(odFocal, "p_value")),
         DHARMa_Dispersion_p = c(getNum(dispRich, "p.value"), getNum(dispFocal, "p.value")),
         DHARMa_Uniformity_p = c(getNum(testUniformity(simRich, plot = FALSE), "p.value"),
                                 getNum(testUniformity(simFocal, plot = FALSE), "p.value")),
         MoransI_Observed = c(getNum(moranRich$statistic, "observed"),
                              getNum(moranFocal$statistic, "observed")),
         MoransI_Expected = c(getNum(moranRich$statistic, "expected"),
                              getNum(moranFocal$statistic, "expected")),
         MoransI_p = c(getNum(moranRich, "p.value"), getNum(moranFocal, "p.value")),
         GenPois_DispersionIndex = c(sigma(fitsRichGP[[rownames(selRichGP)[1]]]),
                                     sigma(fitsFocalGP[[rownames(selFocalGP)[1]]])))
diagnostics
write_csv(diagnostics, here(ResultsPath, "TopModel_Diagnostics.csv"))
```

| Line(s) | What it does, and why |
|:---|:---|
| 267 to 270 | `getNum()` safely pulls one number out of a test result: `tryCatch()` returns `NULL` instead of stopping if something goes wrong, and the function returns `NA` when the value is missing |
| 271 to 286 | One row per response: the best model's name, the dispersion ratio and its p-value, DHARMa's dispersion and uniformity (KS) p-values, Moran's I observed and expected values and p-value, and the generalized Poisson dispersion index |
| 287 to 288 | Print and save as TopModel_Diagnostics.csv, so every diagnostic number in the paper is in a file |

**Concepts in this section:** [[here()]] · [[read_csv() and write_csv()]] · [[DHARMa Functions]] · [[Moran's I]] · [[tryCatch()]] · [[Writing Functions]] · [[Missing Value (NA)]]

## Lines 290 to 322: coefficients and rate ratios

```r title="Analysis.R, lines 290 to 322" showLineNumbers{290}
#=============================================================================
## Estimates from the top models

# Coefficient table for a model, with 95% confidence intervals. Because of
# the log link, exp(estimate) is a rate ratio: the multiplicative change in
# expected richness for a one-unit change in the predictor (one standard
# deviation for the _z habitat covariates). E.g. 1.10 = 10% more species.
coefTable <- function(fit, response, model) {
  summary(fit)$coefficients %>%
    as.data.frame() %>%
    rownames_to_column("Covariate") %>%
    mutate(CI_0.025 = Estimate - (`Std. Error` * 1.96),
           CI_0.975 = Estimate + (`Std. Error` * 1.96),
           RateRatio = exp(Estimate),
           RR_0.025 = exp(CI_0.025),
           RR_0.975 = exp(CI_0.975),
           Response = response,
           Model = model)
}

# Estimates for every model within 2 AICc of the best one (models that are
# about equally well supported), for each response.
closeModels <- function(sel, fits, response) {
  keep <- rownames(sel)[sel$delta < 2]
  bind_rows(lapply(keep, function(m) coefTable(fits[[m]], response, m)))
}
coefRich <- closeModels(selRich, fitsRich, "All species")
coefFocal <- closeModels(selFocal, fitsFocal, "Focal species")
coefRich
coefFocal

write_csv(bind_rows(coefRich, coefFocal),
          here(ResultsPath, "TopModel_Coefficients.csv"))
```

| Line(s) | What it does, and why |
|:---|:---|
| 297 to 308 | `coefTable()` takes the coefficient table from `summary(fit)` (Estimate, Std. Error, z value, Pr(>\|z\|)), adds the Wald 95% CI on the log scale (estimate ± 1.96 SE), the rate ratio `exp(Estimate)` and the exponentiated CI, and labels the response and model |
| 312 to 315 | `closeModels()` keeps every model with ΔAICc below 2 and stacks their coefficient tables |
| 316 to 322 | For all species only M3c qualifies; for focal species, M3a and M1. Saved as TopModel_Coefficients.csv |

**Concepts in this section:** [[here()]] · [[read_csv() and write_csv()]] · [[mutate()]] · [[Focal Species]] · [[model.sel()]] · [[Wald Interval]] · [[Rate Ratio]] · [[rownames_to_column()]] · [[bind_rows()]] · [[Two-Unit Rule]] · [[lapply() and sapply()]] · [[Writing Functions]]

## Lines 324 to 355: property variance and property effects

```r title="Analysis.R, lines 324 to 355" showLineNumbers{324}
# How much of the difference among properties does habitat explain? Compare
# the Site random intercept variance in the null model with the variance in
# the top model. The percent drop is the share of among-property variance
# that the habitat covariates account for.
siteVar <- function(fit) as.data.frame(VarCorr(fit))$vcov[1]
siteVariance <-
  tibble(Response = c("All species", "Focal species"),
         TopModel = c(rownames(selRich)[1], rownames(selFocal)[1]),
         SiteVar_Null = c(siteVar(fitsRich$M0_Null), siteVar(fitsFocal$M0_Null)),
         SiteVar_Top = c(siteVar(topRich), siteVar(topFocal))) %>%
  mutate(PercentExplained = 100 * (1 - SiteVar_Top / SiteVar_Null))
siteVariance
write_csv(siteVariance, here(ResultsPath, "SiteVariance_Explained.csv"))

# The estimated effect of each property (its random intercept), as a rate
# ratio relative to an average property (1 = average; 0.90 = 10% fewer
# species), in the null model and in the top model.
propEffects <- function(fit, response, model) {
  re <- ranef(fit)$Site
  tibble(Response = response,
         Model = model,
         Site = rownames(re),
         RandomIntercept = re[["(Intercept)"]],
         RateRatio = exp(re[["(Intercept)"]]))
}
propertyEffects <-
  bind_rows(propEffects(fitsRich$M0_Null, "All species", "M0_Null"),
            propEffects(topRich, "All species", rownames(selRich)[1]),
            propEffects(fitsFocal$M0_Null, "Focal species", "M0_Null"),
            propEffects(topFocal, "Focal species", rownames(selFocal)[1]))
propertyEffects
write_csv(propertyEffects, here(ResultsPath, "PropertyEffects.csv"))
```

| Line(s) | What it does, and why |
|:---|:---|
| 328 | `siteVar()` extracts the property random intercept variance from `VarCorr()` |
| 329 to 336 | Variance in the null model and in the best model, and `PercentExplained = 100 × (1 − top / null)`. Saved as SiteVariance_Explained.csv |
| 341 to 348 | `propEffects()`: `ranef(fit)$Site` gives each property's predicted random intercept; its exponential is the property's rate ratio relative to an average property |
| 349 to 355 | For the null and best models of both responses; saved as PropertyEffects.csv |

**Concepts in this section:** [[here()]] · [[read_csv() and write_csv()]] · [[mutate()]] · [[Rate Ratio]] · [[VarCorr()]] · [[ranef()]] · [[Variance-Covariance Matrix]] · [[bind_rows()]] · [[Random Intercept]] · [[Property Variance]] · [[Writing Functions]]

## Lines 357 to 391: the rate ratio dot plot

```r title="Analysis.R, lines 357 to 391" showLineNumbers{357}
#=============================================================================
## Make plots

# Dot plot of rate ratios (with 95% CIs) from the top model of each
# response. Values right of the dashed line (1) mean more species; left
# means fewer.
# Readable names for the covariates in the plot
covNames <- c(SpCov3_z = "Spatial covariance, 0.81 ha (per SD)",
              SpCov9_z = "Spatial covariance, 7.29 ha (per SD)",
              SpCov27_z = "Spatial covariance, 65.61 ha (per SD)",
              Tree50_z = "Tree cover within 50 m (per SD)",
              Scrub50_z = "Scrub cover within 50 m (per SD)",
              WindMean = "Mean wind code (per step)",
              SkyMean = "Mean sky code (per step)")

dotplotDF <-
  bind_rows(coefTable(topRich, "All species", rownames(selRich)[1]),
            coefTable(topFocal, "Focal species", rownames(selFocal)[1])) %>%
  filter(Covariate != "(Intercept)") %>%
  mutate(Label = unname(covNames[Covariate]))

coefPlot <-
  ggplot(dotplotDF,
         aes(x = RateRatio, y = Label,
             xmin = RR_0.025, xmax = RR_0.975)) +
  geom_errorbar(width = 0.1) +
  geom_point(size = 2) +
  geom_vline(xintercept = 1, linetype = 2, color = "darkred") +
  facet_wrap(~ Response, scales = "free") +
  theme_bw() +
  theme(axis.title = element_text(size = 14),
        axis.text = element_text(size = 9)) +
  xlab("Rate ratio (multiplicative change in expected richness)") +
  ylab("Covariate")
coefPlot
```

| Line(s) | What it does, and why |
|:---|:---|
| 364 to 370 | `covNames`: readable labels for the plot |
| 372 to 376 | Coefficient tables of both best models, without the intercept, with a label for each covariate |
| 378 to 391 | The plot: rate ratio on the x axis, covariate on the y axis, error bars for the CIs, a dashed line at 1, and one panel per response with its own scales (`scales = "free"`) |

**Concepts in this section:** [[mutate()]] · [[filter()]] · [[Tree Cover]] · [[Rate Ratio]] · [[ggplot2]] · [[bind_rows()]]

## Lines 393 to 421: how the prediction curves are calculated

```r title="Analysis.R, lines 393 to 421" showLineNumbers{393}
# Predicted richness from the top model across each habitat covariate in
# it, holding the other covariates at their mean (0 for the _z covariates)
# and leaving out the Site effect (an average property), with a 95%
# confidence band from the fixed effects. The x axis is in the covariate's
# original units. Raw point values are shown behind.
predCurve <- function(fit, response) {
  habVars <- intersect(c("SpCov3_z", "SpCov9_z", "SpCov27_z", "Tree50_z", "Scrub50_z"),
                       names(fixef(fit)))
  bind_rows(lapply(habVars, function(v) {
    newDat <- tibble(x = seq(min(ptClean[[v]]), max(ptClean[[v]]), length.out = 100),
                     SpCov3_z = 0, SpCov9_z = 0, SpCov27_z = 0, Tree50_z = 0, Scrub50_z = 0,
                     WindMean = mean(ptClean$WindMean), SkyMean = mean(ptClean$SkyMean))
    newDat[[v]] <- newDat$x
    # Back to original units: x * SD + mean of the unstandardized column
    rawCol <- sub("_z", "", v)
    # Prediction on the log scale and its standard error, from the model
    # matrix (X) and the covariance matrix of the fixed effects (V):
    # SE = sqrt(diagonal of X V X')
    X <- model.matrix(delete.response(terms(fit, fixed.only = TRUE)), newDat)
    eta <- as.vector(X %*% fixef(fit))
    se <- sqrt(rowSums((X %*% as.matrix(vcov(fit))) * X))
    tibble(Covariate = rawCol,
           Value = newDat$x * sd(ptClean[[rawCol]]) + mean(ptClean[[rawCol]]),
           Predicted = exp(eta),
           Lower = exp(eta - 1.96 * se),
           Upper = exp(eta + 1.96 * se),
           Response = response)
  }))
}
```

This is the most mathematical code in the project.

| Line(s) | What it does, and why |
|:---|:---|
| 399 to 400 | The habitat covariates in the model (`intersect()` of a list with the names of the model's fixed effects) |
| 401 to 405 | For each one, `newDat` holds 100 evenly spaced values from its minimum to its maximum, with the other habitat z-scores at 0 and wind and sky at their means |
| 407 | The name of the unstandardized column ("Tree50_z" becomes "Tree50") |
| 411 | `X`, the model matrix: one row per prediction, with a column of 1s for the intercept and one column per predictor |
| 412 | `eta = X β`: the predicted log richness for each row |
| 413 | The standard error of each prediction on the log scale: the square root of the diagonal of X V X^T^, where V = `vcov(fit)` is the covariance matrix of the estimated coefficients. `rowSums((X %*% V) * X)` computes exactly that diagonal without building the whole matrix |
| 414 to 419 | Convert x back to original units (z × SD + mean), and the predictions and band ends back to species with `exp()` |

The curves leave out the property random intercept (an average property), and the band shows the uncertainty of the fixed effects only.

**Concepts in this section:** [[Tree Cover]] · [[Wald Interval]] · [[Model Matrix]] · [[Variance-Covariance Matrix]] · [[bind_rows()]] · [[Random Intercept]] · [[lapply() and sapply()]] · [[Writing Functions]]

## Lines 423 to 460: the prediction plot

```r title="Analysis.R, lines 423 to 460" showLineNumbers{423}
predDF <- bind_rows(predCurve(topRich, "All species"),
                    predCurve(topFocal, "Focal species"))

rawDF <-
  ptClean %>%
  select(SpCov3, SpCov9, SpCov27, Tree50, Scrub50, CumRichness, CumFocalRichness) %>%
  pivot_longer(c(CumRichness, CumFocalRichness), names_to = "Response", values_to = "Count") %>%
  mutate(Response = recode(Response,
                           CumRichness = "All species",
                           CumFocalRichness = "Focal species")) %>%
  pivot_longer(c(SpCov3, SpCov9, SpCov27, Tree50, Scrub50),
               names_to = "Covariate", values_to = "Value") %>%
  semi_join(predDF %>% distinct(Covariate, Response), by = c("Covariate", "Response"))

# Clearer names for the plot panels
covLabels <- c(SpCov3 = "Spatial covariance (0.81 ha)",
               SpCov9 = "Spatial covariance (7.29 ha)",
               SpCov27 = "Spatial covariance (65.61 ha)",
               Tree50 = "Tree cover within 50 m (%)",
               Scrub50 = "Scrub cover within 50 m (%)")

predPlot <-
  ggplot() +
  geom_jitter(data = rawDF, aes(x = Value, y = Count),
              height = 0.15, width = 0, alpha = 0.2) +
  geom_ribbon(data = predDF, aes(x = Value, ymin = Lower, ymax = Upper),
              fill = "darkred", alpha = 0.2) +
  geom_line(data = predDF, aes(x = Value, y = Predicted),
            color = "darkred", linewidth = 1) +
  facet_wrap(~ Response + Covariate, scales = "free", nrow = 2,
             labeller = labeller(Covariate = covLabels, .multi_line = FALSE)) +
  theme_bw() +
  theme(axis.title = element_text(size = 14),
        axis.text = element_text(size = 9),
        strip.text = element_text(size = 9)) +
  xlab("Covariate value") +
  ylab("Species per point (3 visits)")
predPlot
```

| Line(s) | What it does, and why |
|:---|:---|
| 423 to 424 | Prediction curves for both best models |
| 426 to 435 | The observed values in "long" form (one row per point, response and covariate), keeping only the covariates in each response's best model |
| 438 to 442 | Panel titles |
| 444 to 460 | The plot: jittered observed points, the confidence band (`geom_ribbon`), the prediction line, and one panel per response and covariate in two rows |

**Concepts in this section:** [[mutate()]] · [[semi_join()]] · [[distinct()]] · [[Tree Cover]] · [[Cumulative Richness]] · [[ggplot2]] · [[pivot_longer()]] · [[bind_rows()]]

## Lines 462 to 486: the boxplot and saving the figures

```r title="Analysis.R, lines 462 to 486" showLineNumbers{462}
# Boxplot of richness by site.
richnessPlot <-
  ptClean %>%
  pivot_longer(c(CumRichness, CumFocalRichness), names_to = "Response", values_to = "Count") %>%
  mutate(Response = recode(Response,
                           CumRichness = "All species",
                           CumFocalRichness = "Focal species")) %>%
  ggplot(aes(x = Site, y = Count)) +
  geom_boxplot(fill = "grey85", outlier.shape = NA) +
  geom_jitter(width = 0.15, height = 0.1, alpha = 0.3) +
  facet_wrap(~ Response, scales = "free_y") +
  theme_bw() +
  theme(axis.title = element_text(size = 14),
        axis.text = element_text(size = 11)) +
  xlab("Property") +
  ylab("Species per point (3 visits)")
richnessPlot

# Save figures
ggsave(here(FiguresPath, "RichnessBySite_Boxplot.png"),
       plot = richnessPlot, width = 9, height = 4.5, dpi = 300)
ggsave(here(FiguresPath, "TopModel_RateRatios_Dotplot.png"),
       plot = coefPlot, width = 9, height = 4.5, dpi = 300)
ggsave(here(FiguresPath, "TopModel_PredictedRichness.png"),
       plot = predPlot, width = 10, height = 6, dpi = 300)
```

| Line(s) | What it does, and why |
|:---|:---|
| 463 to 478 | Boxplots of richness by property for both responses, with every point drawn and jittered (`outlier.shape = NA` stops the boxplot from drawing outliers a second time) |
| 481 to 486 | `ggsave()` saves the three ggplot figures at 300 dots per inch |

**Concepts in this section:** [[here()]] · [[mutate()]] · [[Cumulative Richness]] · [[ggplot2]] · [[ggsave()]] · [[pivot_longer()]] · [[Missing Value (NA)]]

## Lines 488 to 494: record the software versions

```r title="Analysis.R, lines 488 to 494" showLineNumbers{488}
#=============================================================================
## Record the R and package versions used (for the citations in the paper)
pkgs <- c("lme4", "MuMIn", "performance", "DHARMa", "glmmTMB", "tidyverse", "here")
pkgVersions <- sapply(pkgs, function(p) tryCatch(as.character(getNamespaceVersion(p)),
                                                 error = function(e) NA_character_))
writeLines(c(R.version.string, paste(pkgs, pkgVersions)),
           here(ResultsPath, "SessionInfo.txt"))
```

| Line(s) | What it does, and why |
|:---|:---|
| 490 to 494 | Look up each package's version (`NA` if a package is missing) and write the R version and package versions to SessionInfo.txt: R 4.5.1, lme4 2.0-6, MuMIn 1.48.19, performance 0.18.1, DHARMa 0.5.1, glmmTMB 1.1.14, tidyverse 2.0.0 and here 1.0.2 in your run. The citations in your paper use these versions |

**Concepts in this section:** [[here()]] · [[paste() and as.formula()]] · [[DHARMa Functions]] · [[glmmTMB]] · [[tryCatch()]] · [[Session Info]] · [[lapply() and sapply()]] · [[Writing Functions]] · [[Missing Value (NA)]]


---
*Map:* [[MOC - R Code]] · [[Full Wrangling Script]] · [[Full Analysis Script]] · [[Start Here]]
