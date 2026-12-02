---
title: "Glossary A to Z"
type: guide
tags:
  - guide
  - glossary
description: "All 285 atomic notes, alphabetically, each with its one-line definition."
---

Every term, phrase and R function used in the project guide has its own atomic note. All 285 are listed here with their one-line definition. Click any term for the first-principles explanation.


## A
- **[[Abundance]]**: How many individuals of a species are present.
- **[[across()]]**: Apply the same function to several columns.
- **[[AIC]]**: −2 log L + 2K: lack of fit plus a penalty of 2 per parameter. Lower is better.
- **[[AICc]]**: AIC + 2K(K + 1)/(n − K − 1): AIC with a small-sample correction.
- **[[Akaike Weight]]**: Relative support for a model within the set, from 0 to 1, summing to 1.
- **[[Area Sensitivity]]**: Lower occurrence or density of a species in small habitat patches than in large ones.
- **[[Argument]]**: A named input to a function.
- **[[arrange()]]**: Sort rows.
- **[[as.Date()]]**: Convert date text into a real date.
- **[[Assignment Operator]]**: `<-` stores a value under a name.

## B
- **[[Bald Knob NWR]]**: Bald Knob National Wildlife Refuge, property code BK, surveyed 2022.
- **[[Bayes' Theorem]]**: posterior ∝ likelihood × prior.
- **[[Bayesian Statistics]]**: Parameters get probability distributions: prior × likelihood gives the posterior.
- **[[bind_rows()]]**: Stack tables on top of each other.
- **[[Biodiversity]]**: The variety of life: genes, species and ecosystems.
- **[[bobyqa]]**: A derivative-free optimizer used by the project's glmer fits.
- **[[Breeding Season]]**: The months when birds hold territories, sing and nest; in Arkansas roughly May to July.

## C
- **[[Camp Robinson SUA]]**: Camp Robinson Special Use Area, a military training area, property code CR, surveyed 2023.
- **[[Candidate Model Set]]**: The models chosen in advance to represent the hypotheses.
- **[[Categorical Variable (Factor)]]**: A variable with a fixed set of categories rather than amounts.
- **[[check_overdispersion()]]**: performance-package test of the dispersion ratio.
- **[[Collinearity]]**: Two predictors carrying nearly the same information.
- **[[Comment]]**: Text after # is ignored by R; notes for humans.
- **[[Comparison Operators]]**: `==` asks "is equal to?"; one `=` sets an argument.
- **[[Complete Pooling]]**: Ignoring groups: one intercept for everything.
- **[[Complete-Case Analysis]]**: Using only rows with no missing values in the variables analyzed.
- **[[Confidence Interval]]**: A range of values reasonably consistent with the data.
- **[[Confounding]]**: Two variables change together, so their effects cannot be separated.
- **[[Conservative Inference]]**: Intervals wider than they should be, so conclusions understate certainty.
- **[[Continuous and Discrete]]**: Continuous values can be any number; discrete values come in steps, like counts.
- **[[Convergence]]**: The optimizer reaching a stable best set of parameter values.
- **[[Conway-Maxwell-Poisson Distribution]]**: Another count distribution allowing under- or overdispersion; available in glmmTMB.
- **[[Correlation]]**: A standardized covariance from −1 to 1 measuring how strongly two variables move together.
- **[[Count Data]]**: Data that are whole numbers from zero up.
- **[[Covariance]]**: Whether two quantities rise and fall together: positive if they do, negative if one rises as the other falls.
- **[[Covariate]]**: A variable used to explain the response.
- **[[Credible Interval]]**: A Bayesian interval: 95% posterior probability that the parameter lies inside.
- **[[Cumulative Richness]]**: The number of different species detected at a point across its three visits.

## D
- **[[Dark Corner Tract]]**: Dark Corner tract of Cache River National Wildlife Refuge, property code DC, surveyed 2022.
- **[[Data Frame and Tibble]]**: A table: columns are variables, rows are observations. A tibble is the tidyverse version.
- **[[Data Pipeline]]**: The chain of steps that turns raw files into the modeling table.
- **[[DC67 Extra Visit]]**: Point DC67 was surveyed twice in round 1 (June 7 and 8, 2022).
- **[[Delta AICc]]**: A model's AICc minus the lowest AICc in the set.
- **[[Detection Covariate]]**: A variable that affects whether birds are detected rather than whether they are present.
- **[[Detection History]]**: The sequence of detections (1) and non-detections (0) across visits.
- **[[Detection Probability]]**: The probability of detecting a species on one visit, if it is present.
- **[[Detection Record]]**: One row of the raw bird file: one species at one point-visit.
- **[[Deterministic Part]]**: The part of a model that says what you expect to see given the conditions.
- **[[DHARMa]]**: R package that makes simulation-based residuals for any model (Hartig 2026).
- **[[DHARMa Functions]]**: The DHARMa calls used: simulateResiduals, testDispersion, testSpatialAutocorrelation, plot.
- **[[Dickcissel]]**: A sparrow-sized grassland bird of hayfields and prairies; the most widespread focal species.
- **[[dir.create()]]**: Create a folder if it does not exist.
- **[[Dispersion Ratio]]**: Observed spread divided by the spread the model expects; 1 for a perfect Poisson.
- **[[Distance Band]]**: A ring of distance from the point within which birds were counted.
- **[[distinct()]]**: Keep only the first row for each unique combination of named columns.
- **[[Disturbance]]**: An event that kills or removes plants and resets succession, such as fire, grazing, mowing or flooding.
- **[[Dollar Operator]]**: Takes one column from a table.
- **[[Double Bracket Indexing]]**: Takes one element by name, including a name stored in another object.

## E
- **[[Eastern Kingbird]]**: A black-and-white flycatcher of open areas with scattered trees.
- **[[Eastern Meadowlark]]**: A grassland songbird with a yellow breast and black V, nesting on the ground in grass.
- **[[Ecosystem]]**: A community of living things plus the physical place they live in, working as one system.
- **[[Edge]]**: A boundary between two habitat types, such as woodland meeting grassland.
- **[[Estimate]]**: The value of a parameter calculated from one data set.
- **[[Evidence Ratio]]**: The ratio of two models' Akaike weights, exp(ΔΔ/2).
- **[[Exploration, Inference and Prediction]]**: Three goals of modeling, each with its own best practice (Tredennick et al. 2021).
- **[[Exponential and e]]**: e ≈ 2.718; exp(x) = eˣ is always positive and turns adding into multiplying.

## F
- **[[Factorial]]**: k! = 1 × 2 × ... × k; the number of ways to order k things.
- **[[Field Vegetation Measurements]]**: Vegetation measured by hand at the points; not used because missing at many roadside points.
- **[[filter()]]**: Keep the rows that meet a condition.
- **[[First-Visit Rule]]**: Keep the earliest visit of each survey round so every point has exactly three visits.
- **[[Fixed Effect]]**: A parameter estimated freely, such as the slope for tree cover.
- **[[Flood Masking]]**: Removing flooded pixels from satellite imagery, leaving missing values.
- **[[Fly-over]]**: A bird seen only flying over the point, not using the habitat there.
- **[[Focal Species]]**: The six declining grassland species studied by Berry et al. (2026).
- **[[Forb]]**: A non-woody flowering plant that is not a grass, such as a wildflower.
- **[[Four-Letter Alpha Code]]**: A four-letter abbreviation for a bird species, such as DICK for Dickcissel.
- **[[Function]]**: A named action that takes inputs and returns an output.

## G
- **[[Generalist Species]]**: A species that uses many habitat types.
- **[[Generalized Additive Model]]**: A GLM whose effects can be smooth curves, f(x), with penalized wiggliness.
- **[[Generalized Linear Model]]**: A model with a distribution for the response, a linear predictor and a link function.
- **[[Generalized Poisson Distribution]]**: A count distribution whose variance can be smaller or larger than its mean.
- **[[ggplot2]]**: Builds plots layer by layer: data, aesthetics, geometric layers, panels.
- **[[ggsave()]]**: Save a ggplot to a file.
- **[[glmerControl()]]**: Settings for glmer, such as the optimizer.
- **[[GLMM]]**: A GLM with random effects.
- **[[glmmTMB]]**: Package (Brooks et al. 2017) used for the generalized Poisson refit.
- **[[Grassland]]**: An ecosystem dominated by grasses and forbs with few trees, kept open by disturbance.
- **[[Grassland Bird Decline]]**: North American grassland birds lost more than half their breeding population since 1970.
- **[[Grassland Birds]]**: Bird species that need open grassland to breed: ground nesters that feed on insects and seeds.
- **[[Grassland Core]]**: Grassland far from trees, where spatial covariance is near zero.
- **[[Grassland Management]]**: The actions managers take to keep grassland open and suitable for grassland birds.
- **[[Ground Count]]**: The sum of a species' counts in the three distance bands; above zero means it counts.
- **[[group_by() and summarize()]]**: Collapse each group of rows into one summary row.
- **[[Grouping Variable]]**: The variable that defines groups for a random effect.

## H
- **[[H1 Property Identity]]**: Richness differs among properties for reasons beyond the measured habitat.
- **[[H2 Local Habitat]]**: Richness depends on the habitat around each point; property differences mostly reflect habitat.
- **[[Habitat]]**: The place and conditions where a species can live, feed and breed.
- **[[Habitat Covariate]]**: A measured habitat variable used as a predictor.
- **[[Habitat Fragmentation]]**: The breaking up of habitat into smaller, more isolated patches.
- **[[Hectare]]**: A unit of area: 100 m × 100 m, or 10,000 square meters.
- **[[here()]]**: Builds file paths starting from the project folder.
- **[[Hessian]]**: The curvature of the log-likelihood at its peak.
- **[[Hierarchical GAM]]**: A GAM whose smooths can differ among groups, e.g. a shared habitat curve plus property deviations (Pedersen et al. 2019).
- **[[HO55 Data-Entry Fix]]**: A mislabeled one-record "round 3" at HO55 was dropped so the real July 6 visit is kept.
- **[[Holla Bend NWR]]**: Holla Bend National Wildlife Refuge, property code HB, surveyed 2023.
- **[[Howell Tract]]**: Howell tract of Cache River National Wildlife Refuge, property code HO, surveyed 2022.
- **[[Hypothesis]]**: A proposed explanation that makes testable predictions.

## I
- **[[Imperfect Detection]]**: Species present at a point but missed by the observer.
- **[[Independence]]**: Two observations are independent if knowing one tells you nothing extra about the other.
- **[[Information-Theoretic Approach]]**: Comparing a set of models with a criterion such as AICc instead of significance tests.
- **[[Intercept]]**: The expected value of the linear predictor when all predictors are 0.
- **[[Inverse-Distance Weights]]**: Weights of 1/distance, so near neighbors count more.
- **[[isSingular()]]**: TRUE if a fitted model's variance sits at a boundary.

## J
- **[[Join]]**: Combining two tables by matching a shared column, the key.

## K
- **[[K Number of Parameters]]**: The count of estimated parameters, including the intercept and the random-effect variance.
- **[[KS Test]]**: Tests whether residuals follow the expected (uniform) distribution.
- **[[Kullback-Leibler Information]]**: A measure of information lost when one distribution approximates another.

## L
- **[[Lambda (Expected Count)]]**: The Poisson parameter: the expected count, equal to the mean and the variance.
- **[[Laplace Approximation]]**: The method glmer() uses to approximate the likelihood of a GLMM.
- **[[lapply() and sapply()]]**: Apply a function to every element of a list; sapply simplifies to a vector.
- **[[Latitude and Longitude]]**: Position on Earth in decimal degrees north and east.
- **[[Least Squares]]**: Choosing the line that minimizes the sum of squared residuals.
- **[[left_join()]]**: Add matching columns from a second table, keeping every row of the first.
- **[[librarian and shelf()]]**: Installs (if needed) and loads packages in one call.
- **[[Likelihood]]**: The probability of the observed data under particular parameter values.
- **[[Linear Model]]**: y = β0 + β1x + ε, with normal, constant-variance residuals.
- **[[Linear Predictor]]**: η = β0 + β1x1 + β2x2 + ...; the straight-line part of a GLM.
- **[[Link Function]]**: The function connecting the expected response to the linear predictor.
- **[[lme4 and glmer()]]**: The lme4 package (Bates et al. 2015) and its function for fitting GLMMs.
- **[[Log Link]]**: log(λ) = η, so λ = exp(η): positive predictions and multiplicative effects.
- **[[Log-Likelihood]]**: The logarithm of the likelihood; higher (less negative) is better.
- **[[Logarithm]]**: The inverse of exp: log(eˣ) = x; turns multiplying into adding.
- **[[Loggerhead Shrike]]**: A predatory songbird of open country that impales prey on thorns.
- **[[Logical Operators]]**: `!` means NOT, `&` means AND.

## M
- **[[Map Projection]]**: Converting latitude and longitude to flat x-y coordinates in meters.
- **[[Maximum Likelihood]]**: Choosing parameter values that make the observed data most probable.
- **[[MCMC]]**: An algorithm that draws thousands of samples from the posterior.
- **[[Mean]]**: The sum of values divided by how many there are.
- **[[Membership Operator]]**: TRUE where a value is one of a set.
- **[[Missing Value (NA)]]**: A blank where a value should be; R writes it NA.
- **[[Model Assumptions]]**: The conditions under which a model's estimates and intervals are trustworthy.
- **[[Model Averaging]]**: Combining estimates from several models weighted by Akaike weight.
- **[[Model Diagnostics]]**: Checks of whether the best model's assumptions hold.
- **[[Model Formula]]**: "Response ~ predictors": the model's structure written as text.
- **[[Model M1 Cover]]**: Tree cover and scrub cover within 50 m, plus wind, sky and property.
- **[[Model Matrix]]**: The table of predictor values, with a column of 1s for the intercept, that multiplies the coefficients.
- **[[Model Selection]]**: Choosing among models by weighing fit against complexity.
- **[[model.sel()]]**: MuMIn function that builds a model-selection table ranked by AICc.
- **[[Models M2a to M2c]]**: Spatial covariance at one scale alone, plus wind, sky and property.
- **[[Models M3a to M3c]]**: Spatial covariance at one scale plus tree and scrub cover, plus wind, sky and property.
- **[[Moran's I]]**: A measure of spatial autocorrelation; near 0 means none.
- **[[Multi-Species Occupancy Model]]**: An occupancy model fitted to all species together.
- **[[mutate()]]**: Add new columns or change existing ones.

## N
- **[[n(), n_distinct() and first()]]**: Number of rows; number of different values; first value in the group.
- **[[N-Mixture Model]]**: Estimates abundance from repeated counts while accounting for detection (Royle 2004).
- **[[National Wildlife Refuge]]**: Federal land managed by the U.S. Fish and Wildlife Service for wildlife.
- **[[Negative Binomial Distribution]]**: A count distribution with an extra parameter allowing more spread than Poisson.
- **[[No Pooling]]**: Estimating each group separately, using only its own data.
- **[[Nonlinearity]]**: An effect that is not a straight line on the model's scale.
- **[[Normal Distribution]]**: The symmetric bell curve, described by a mean and an SD.
- **[[Northern Bobwhite]]**: A ground-dwelling quail of grassland and shrub mosaics.
- **[[Null Model (M0)]]**: The model with no habitat terms: wind, sky and the property random intercept.

## O
- **[[Object]]**: A named thing stored in R: a number, a table, a model.
- **[[Observer]]**: The person or people who did the count, recorded by initials.
- **[[Occupancy Model]]**: Separates the probability a species is present (ψ) from the probability it is detected (p).
- **[[Occupancy Probability (psi)]]**: The probability that a site is occupied by a species.
- **[[Optimizer]]**: The algorithm that searches for the parameter values maximizing the likelihood.
- **[[Outlier Test]]**: Tests whether too many observations fall outside all simulations.
- **[[Overdispersion]]**: More spread than a Poisson expects.
- **[[Overfitting]]**: Fitting the noise of one data set, so new data are predicted badly.

## P
- **[[p-value]]**: z
- **[[Package]]**: A bundle of R functions written by others, installed once and loaded each session.
- **[[Parameter]]**: An unknown number in a model, estimated from data.
- **[[Parsimony]]**: Prefer the simplest model that explains the data well.
- **[[Partial Pooling]]**: Each group's estimate is a compromise between its own data and the overall average.
- **[[paste() and as.formula()]]**: paste() joins text; as.formula() turns text into a model formula.
- **[[Pearson Residual]]**: (observed − expected) / √expected.
- **[[Per-SD Effect]]**: An effect expressed per standard deviation of a standardized predictor.
- **[[Percent Cover]]**: The share of the ground covered by a plant group when seen from above.
- **[[Perennial Forb and Grass Cover]]**: The RAP layer for long-lived grasses and forbs; the grass side of spatial covariance.
- **[[Pipe Operator]]**: Passes the result on the left into the function on the right. Read it as "then".
- **[[pivot_longer()]]**: Turn several columns into rows (wide to long).
- **[[Pixel]]**: The smallest square of a satellite map, here 30 m × 30 m.
- **[[png() and dev.off()]]**: Open an image file, draw into it, then close and save it.
- **[[Point Count]]**: A survey where an observer stands at a fixed point for a set time and records every bird seen or heard.
- **[[Point-Visit]]**: One survey of one point on one date in one survey round.
- **[[Poisson Distribution]]**: The basic count distribution; one parameter λ is both its mean and its variance.
- **[[Posterior]]**: What is plausible about a parameter after combining prior and data.
- **[[Prediction Curve and Confidence Band]]**: Model predictions across a covariate's range with a 95% band, other covariates held at their means.
- **[[Prior]]**: What is plausible about a parameter before seeing the data.
- **[[Probability]]**: A number from 0 to 1 describing how likely something is.
- **[[Probability Distribution]]**: A rule saying how likely each possible value of a random variable is.
- **[[Property]]**: One of the five conservation areas where points were surveyed; called Site in the code.
- **[[Property Variance]]**: The variance of the property random intercepts: how much properties differ.
- **[[Pseudoreplication]]**: Treating non-independent observations as independent replicates (Hurlbert 1984).
- **[[ptClean]]**: The final table: one row per survey point, the only table the models use.

## Q
- **[[QQ Plot]]**: Plots residuals against where they should be under a perfect model; good fits follow the diagonal.
- **[[Quantile Regression]]**: A regression line for a chosen percentile (here 25%, 50%, 75%) of the residuals.
- **[[Quantile Test]]**: DHARMa's test of whether residual quantiles drift with the predicted value.

## R
- **[[R and RStudio]]**: R is a programming language for statistics; RStudio is the program you write and run it in.
- **[[Random Effect]]**: Group-level deviations treated as draws from a distribution with an estimated variance.
- **[[Random Intercept]]**: Site); Random intercept for property
- **[[Random Seed]]**: Fixes R's random number generator so simulations repeat exactly.
- **[[Random Variable]]**: A quantity whose value is unknown until observed.
- **[[ranef()]]**: Extracts each group's predicted random effect.
- **[[Rangeland Analysis Platform]]**: Satellite-based maps of plant cover at 30 m resolution across U.S. rangelands.
- **[[Rate Ratio]]**: exp(β): the factor by which the expected count changes per unit of a predictor.
- **[[read_csv() and write_csv()]]**: Read a CSV into a tibble; save a tibble as CSV. read_csv trims spaces at ends by default.
- **[[README Data Dictionary]]**: A text file explaining every column and file in a project.
- **[[recode()]]**: Rename values.
- **[[Regular Expression]]**: A pattern language for matching text.
- **[[Remote Sensing]]**: Measuring the land from a distance, usually with satellite or aircraft images.
- **[[Repeat Visits]]**: Surveying the same point more than once in a season.
- **[[replace_na() and coalesce()]]**: Replace missing values.
- **[[Reproducibility]]**: Anyone can rerun the analysis and get the same numbers.
- **[[Residual]]**: The difference between an observation and the model's expectation.
- **[[Residual Degrees of Freedom]]**: n − K: observations minus estimated parameters.
- **[[Response Variable]]**: The variable a model tries to explain.
- **[[Roadside Point]]**: A survey point located along a road.
- **[[rownames_to_column()]]**: Turn row names into an ordinary column.
- **[[RProject]]**: A file that tells RStudio "this folder is the project".

## S
- **[[Sample and Population]]**: The data you have versus the larger world you want to learn about.
- **[[Sample Size n]]**: The number of observations: 376 points.
- **[[Sampling Unit]]**: The independent unit your conclusions are about: here, the survey point.
- **[[Sanity Check]]**: A quick printed check that a step produced the expected numbers.
- **[[scale()]]**: Subtract the mean and divide by the SD.
- **[[Scaled Residual]]**: The share of simulated values below the observed one, from 0 to 1.
- **[[Scissor-tailed Flycatcher]]**: A flycatcher with a very long forked tail, of open country with scattered perches.
- **[[Scrub Cover]]**: Percent of the area within 50 m covered by shrubs.
- **[[select() and rename()]]**: Keep, order or rename columns.
- **[[semi_join()]]**: Keep rows of the first table that have a match in the second, adding no columns.
- **[[Sensitivity Analysis]]**: Re-running an analysis with a different, defensible choice to see if conclusions change.
- **[[Session Info]]**: A record of the R and package versions used.
- **[[Shrinkage]]**: The pulling of group estimates toward the overall average in partial pooling.
- **[[Simulation]]**: Generating artificial data from a model to see what it predicts.
- **[[Singular Fit]]**: A fit in which a variance is estimated at a boundary such as zero.
- **[[Skewness]]**: Asymmetry in a distribution: a long tail on one side.
- **[[Sky Code]]**: Sky-condition code: 0 clear, 1 partly cloudy, 2 overcast, 4 fog or smoke, 5 drizzle.
- **[[Slope]]**: How much the response changes per one-unit increase in a predictor.
- **[[Smooth Term]]**: A flexible curve f(x) estimated from the data with a penalty against wiggles.
- **[[source()]]**: Run another R script from this one.
- **[[Spatial Autocorrelation]]**: Nearby points being more similar than distant ones, beyond what predictors explain.
- **[[Spatial Covariance]]**: Covariance between tree cover and grass cover among the pixels in a window around a point.
- **[[Spatial Scale]]**: The size of the area over which a pattern or process is measured.
- **[[Spearman's Rank Correlation]]**: Correlation computed on ranks, robust to skew and outliers.
- **[[Specialist Species]]**: A species tied to one habitat type.
- **[[Species and Scientific Names]]**: A species is a group of organisms that can interbreed; each has a two-part scientific name.
- **[[Species Richness]]**: The number of different species.
- **[[Standard Deviation]]**: The square root of the variance: spread in the original units.
- **[[Standard Error]]**: How much an estimate would vary from sample to sample.
- **[[Standardization (z-score)]]**: Rescaling a variable to mean 0 and SD 1: z = (x − mean) / SD.
- **[[Statistical Model]]**: A description of how data are produced: an expected part plus random scatter.
- **[[Stepwise Selection]]**: Building models step by step from the winners of earlier comparisons.
- **[[Stochastic Part]]**: The part of a model that says how observations scatter around the expectation.
- **[[str_trim() and str_extract()]]**: Trim spaces from text; pull out the part of text matching a pattern.
- **[[Stray Spaces in Codes]]**: Invisible spaces in text codes that make one category look like two.
- **[[summary() and coefficients]]**: summary() prints estimates, SEs, z and p; vcov() gives the coefficient covariance matrix.
- **[[Survey Point]]**: A fixed location where point counts are made; the sampling unit.
- **[[Survey Round]]**: The first, second or third visit of the season to a point.

## T
- **[[table()]]**: Count how often each value occurs.
- **[[The Five Properties]]**: The five Arkansas properties and how they differ.
- **[[tibble()]]**: Make a new table.
- **[[Tidy Data]]**: Each column one variable, each row one observation, each table one kind of observation.
- **[[tidyverse]]**: A family of packages (dplyr, readr, tidyr, stringr, ggplot2...) sharing one style.
- **[[Tobler's First Law]]**: "Everything is related to everything else, but near things are more related than distant things" (Tobler 1970).
- **[[Tree Avoidance]]**: The tendency of grassland specialists to stay away from trees and the edges they create.
- **[[Tree Cover]]**: Percent woodland plus forest within 50 m of a point.
- **[[Tree-Grass Boundary]]**: A place where tree cover and grass cover are spatially separated; negative spatial covariance.
- **[[tryCatch()]]**: Try some code; do something else if it fails.
- **[[Two-Unit Rule]]**: Models within about 2 AICc units of the best are treated as similarly supported.

## U
- **[[Underdispersion]]**: Less spread than a Poisson expects.
- **[[Uniform Distribution]]**: Every value in a range equally likely: flat.
- **[[Uninformative Parameter]]**: A parameter that explains little but lands its model within about 2 AICc of the best.
- **[[Unit of Analysis]]**: The thing one row of a table describes.
- **[[USGS Data Release]]**: The public U.S. Geological Survey data set behind the project.

## V
- **[[VarCorr()]]**: Extracts random-effect variances from a fitted model.
- **[[Variance]]**: The average squared distance from the mean, a measure of spread.
- **[[Variance-Covariance Matrix]]**: The matrix of variances and covariances of the estimated coefficients.
- **[[Vector]]**: An ordered set of values of one type, made with c().

## W
- **[[Wald Interval]]**: A confidence interval built as estimate ± 1.96 SE.
- **[[Wind (Beaufort Scale)]]**: Wind strength code: 0 calm, 1 light air, 2 light breeze, 3 gentle breeze.
- **[[Window Size]]**: The square block of pixels around a point over which spatial covariance is computed.
- **[[Woody Encroachment]]**: The spread of shrubs and trees into grassland when disturbance stops.
- **[[Writing Functions]]**: Packaging steps into your own function so they can be reused.

## Z
- **[[z-value]]**: Estimate divided by its standard error.

---
*Map:* [[Start Here]] · [[Learning Path]]
