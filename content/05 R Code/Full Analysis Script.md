---
title: "Full Analysis Script"
type: code
tags:
  - code
  - r-code
description: "The complete final GrasslandBirdRichness_Analysis.R, exactly as submitted (with the HO55 fix)."
---

The complete `GrasslandBirdRichness_Analysis.R` from Final_Draft_Submission/GrasslandBirdRichness, 494 lines. For the line-by-line explanation see [[Analysis Script Walkthrough]].

```r title="GrasslandBirdRichness_Analysis.R" showLineNumbers
###############################################################################
########### Grassland Bird Richness - Analysis #################################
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

#=============================================================================
## Record the R and package versions used (for the citations in the paper)
pkgs <- c("lme4", "MuMIn", "performance", "DHARMa", "glmmTMB", "tidyverse", "here")
pkgVersions <- sapply(pkgs, function(p) tryCatch(as.character(getNamespaceVersion(p)),
                                                 error = function(e) NA_character_))
writeLines(c(R.version.string, paste(pkgs, pkgVersions)),
           here(ResultsPath, "SessionInfo.txt"))
```

---
*Map:* [[MOC - R Code]] · [[Full Wrangling Script]] · [[Full Analysis Script]] · [[Start Here]]
