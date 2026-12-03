---
title: "Glossary A to Z"
type: guide
tags:
  - guide
  - glossary
description: "All 285 atomic notes, alphabetically, each with its one-line definition."
---

Every term, phrase and R function used in the project has its own short note. All 285 are listed here with a one-line definition. Click any term for a plain-English explanation.


## A
- **[[Abundance]]**: How many individual birds of a species are present.
- **[[across()]]**: Apply the same change to several columns at once.
- **[[AIC]]**: A model score: lack of fit plus 2 points for each parameter. Lower is better.
- **[[AICc]]**: AIC with an extra penalty for small samples.
- **[[Akaike Weight]]**: Each model's share of the support among the models compared; all weights add up to 1.
- **[[Area Sensitivity]]**: Some species are found less often in small habitat patches than in large ones.
- **[[Argument]]**: An input or setting you give to a function.
- **[[arrange()]]**: Sort rows.
- **[[as.Date()]]**: Turn date text into a real date R can sort.
- **[[Assignment Operator]]**: The arrow <- stores a value under a name.

## B
- **[[Bald Knob NWR]]**: Bald Knob National Wildlife Refuge, code BK, surveyed in 2022.
- **[[Bayes' Theorem]]**: Updated belief is proportional to (how well it predicted the data) × (prior belief).
- **[[Bayesian Statistics]]**: An approach where every unknown gets a probability distribution: prior belief updated by the data.
- **[[bind_rows()]]**: Stack tables on top of each other.
- **[[Biodiversity]]**: The variety of life, which is more than just the number of species.
- **[[bobyqa]]**: A reliable search method (optimizer) used for the project's models.
- **[[Breeding Season]]**: The months when birds hold territories, sing and nest; in Arkansas roughly May to July.

## C
- **[[Camp Robinson SUA]]**: Camp Robinson Special Use Area, a military training area, code CR, surveyed in 2023.
- **[[Candidate Model Set]]**: The models chosen in advance to represent the hypotheses.
- **[[Categorical Variable (Factor)]]**: A variable whose values are categories (labels), not amounts.
- **[[check_overdispersion()]]**: A test from the performance package of whether the spread matches Poisson.
- **[[Collinearity]]**: Two predictors that carry nearly the same information.
- **[[Comment]]**: Text after # is ignored by R; it is a note for people.
- **[[Comparison Operators]]**: == asks "is it equal?"; a single = sets an argument.
- **[[Complete Pooling]]**: Ignoring the groups: one baseline for everything.
- **[[Complete-Case Analysis]]**: Using only the rows that have no missing values.
- **[[Confidence Interval]]**: A range of values that are reasonably consistent with the data.
- **[[Confounding]]**: Two things always change together, so their effects can't be told apart.
- **[[Conservative Inference]]**: Uncertainty ranges that are wider than they need to be, so the results claim less certainty than they could.
- **[[Continuous and Discrete]]**: Continuous values can be any number; discrete values come in steps, like counts.
- **[[Convergence]]**: The search finished properly and found a stable best answer.
- **[[Conway-Maxwell-Poisson Distribution]]**: Another count distribution whose spread can be tighter or looser than Poisson.
- **[[Correlation]]**: A number from −1 to 1 that says how strongly two things move together.
- **[[Count Data]]**: Data that are whole numbers from zero up, like the number of species.
- **[[Covariance]]**: A number that says whether two things go up and down together.
- **[[Covariate]]**: A variable used to explain the response.
- **[[Credible Interval]]**: A Bayesian range with a 95% probability of containing the true value.
- **[[Cumulative Richness]]**: The number of different species found at a point across all three visits.

## D
- **[[Dark Corner Tract]]**: Dark Corner tract of Cache River National Wildlife Refuge, code DC, surveyed in 2022.
- **[[Data Frame and Tibble]]**: A table in R: columns are variables, rows are observations. A tibble is the tidyverse version.
- **[[Data Pipeline]]**: The chain of steps that turns the raw files into the table the models use.
- **[[DC67 Extra Visit]]**: Point DC67 was visited twice in round 1 (June 7 and 8, 2022).
- **[[Delta AICc]]**: How far a model's AICc is behind the best model's.
- **[[Detection Covariate]]**: Something that affects whether birds are detected, not whether they are there.
- **[[Detection History]]**: The pattern of found (1) and not found (0) across visits.
- **[[Detection Probability]]**: The chance of detecting a species on one visit, if it is there.
- **[[Detection Record]]**: One row of the raw bird file: one species at one point on one visit.
- **[[Deterministic Part]]**: The part of a model that says what you expect to see under given conditions.
- **[[DHARMa]]**: An R package that checks models by comparing real data with data simulated from the model (Hartig 2026).
- **[[DHARMa Functions]]**: The DHARMa commands used: simulate, test spread, test nearby similarity, plot.
- **[[Dickcissel]]**: A sparrow-sized grassland bird of hayfields and prairies; the most widespread focal species.
- **[[dir.create()]]**: Create a folder if it doesn't exist yet.
- **[[Dispersion Ratio]]**: The actual spread divided by the spread the model expects; 1 means a perfect Poisson.
- **[[Distance Band]]**: A distance ring around the point within which birds were counted.
- **[[distinct()]]**: Keep only the first row for each unique combination of chosen columns.
- **[[Disturbance]]**: An event like fire, grazing, mowing or flooding that kills or removes plants and keeps land from turning into forest.
- **[[Dollar Operator]]**: Picks one column out of a table.
- **[[Double Bracket Indexing]]**: Picks one item by name, even when the name is stored in another object.

## E
- **[[Eastern Kingbird]]**: A black-and-white flycatcher of fields with a few trees.
- **[[Eastern Meadowlark]]**: A grassland songbird with a yellow chest and a black V, nesting on the ground.
- **[[Ecosystem]]**: A community of living things plus the place they live in, working together as one system.
- **[[Edge]]**: The boundary where two habitats meet, such as woodland meeting grassland.
- **[[Estimate]]**: The value of a parameter calculated from your data.
- **[[Evidence Ratio]]**: How many times better supported one model is than another.
- **[[Exploration, Inference and Prediction]]**: Three reasons to build a model, each with its own best methods (Tredennick et al. 2021).
- **[[Exponential and e]]**: e is about 2.718; exp(x) means e to the power x, which is always positive and turns adding into multiplying.

## F
- **[[Factorial]]**: k! means 1 × 2 × ... × k.
- **[[Field Vegetation Measurements]]**: Vegetation measured by hand at the points; not used because they are missing at many points.
- **[[filter()]]**: Keep only the rows that meet a condition.
- **[[First-Visit Rule]]**: Keep the earliest visit of each survey round, so every point has exactly three visits.
- **[[Fixed Effect]]**: An effect the model estimates directly, such as the effect of tree cover.
- **[[Flood Masking]]**: Blanking out flooded areas in satellite images, which leaves missing values.
- **[[Fly-over]]**: A bird seen only flying over the point, not using the habitat there.
- **[[Focal Species]]**: The six declining grassland bird species studied by Berry et al. (2026).
- **[[Forb]]**: A soft-stemmed flowering plant that is not a grass, such as a wildflower.
- **[[Four-Letter Alpha Code]]**: A four-letter short code for a bird species, such as DICK for Dickcissel.
- **[[Function]]**: A named command that takes inputs and gives back a result.

## G
- **[[Generalist Species]]**: A species that can live in many kinds of habitat.
- **[[Generalized Additive Model]]**: A GLM whose effects can be smooth curves instead of straight lines.
- **[[Generalized Linear Model]]**: A model that keeps the "add up the effects" idea of a straight line but uses a distribution that fits the data, like Poisson for counts.
- **[[Generalized Poisson Distribution]]**: A count distribution whose spread can be smaller or larger than its average.
- **[[ggplot2]]**: The tidyverse package for making plots, built up in layers.
- **[[ggsave()]]**: Save a ggplot graph to a file.
- **[[glmerControl()]]**: Settings for glmer(), such as which search method to use.
- **[[GLMM]]**: A GLM with random effects: the right distribution for the data plus a baseline for each group.
- **[[glmmTMB]]**: An R package (Brooks et al. 2017) used for the generalized Poisson check.
- **[[Grassland]]**: Land covered mostly by grasses and wildflowers with few trees, kept open by fire, grazing or mowing.
- **[[Grassland Bird Decline]]**: North American grassland birds have lost more than half of their numbers since 1970.
- **[[Grassland Birds]]**: Bird species that need open grassland to breed, often nesting on the ground.
- **[[Grassland Core]]**: The open middle of a grassland, far from trees; spatial covariance near zero.
- **[[Grassland Management]]**: What land managers do to keep grassland open and good for grassland birds.
- **[[Ground Count]]**: The total of a species' counts in the three distance bands; if it is above zero, the species counts.
- **[[group_by() and summarize()]]**: Split rows into groups and make one summary row per group.
- **[[Grouping Variable]]**: The variable that says which observations belong together, for a random effect.

## H
- **[[H1 Property Identity]]**: The number of species differs between properties for reasons beyond the habitat you measured.
- **[[H2 Local Habitat]]**: The number of species depends on the habitat around each point; property differences mostly reflect habitat.
- **[[Habitat]]**: The place and conditions where a species can live, feed and breed.
- **[[Habitat Covariate]]**: A measured habitat number used as a predictor in a model.
- **[[Habitat Fragmentation]]**: Habitat broken up into smaller, more separated patches.
- **[[Hectare]]**: A unit of area: a square 100 m on each side.
- **[[here()]]**: Builds file paths starting from the project folder.
- **[[Hessian]]**: A check that the search really ended at a peak.
- **[[Hierarchical GAM]]**: A GAM where the curves can differ between groups, like a shared habitat curve plus property differences (Pedersen et al. 2019).
- **[[HO55 Data-Entry Fix]]**: A wrongly labeled "round 3" record at HO55 was removed so the real July 6 visit is kept.
- **[[Holla Bend NWR]]**: Holla Bend National Wildlife Refuge, code HB, surveyed in 2023.
- **[[Howell Tract]]**: Howell tract of Cache River National Wildlife Refuge, code HO, surveyed in 2022.
- **[[Hypothesis]]**: A proposed explanation that makes predictions you can check.

## I
- **[[Imperfect Detection]]**: Birds that are present at a point but missed by the observer.
- **[[Independence]]**: Two observations are independent if knowing one tells you nothing extra about the other.
- **[[Information-Theoretic Approach]]**: Comparing a set of models with a score like AICc instead of testing each effect against zero.
- **[[Intercept]]**: The model's starting value: the prediction when all predictors are zero.
- **[[Inverse-Distance Weights]]**: Weighting neighbors by 1 divided by distance, so close neighbors count more.
- **[[isSingular()]]**: TRUE if a model's variance came out at an edge value such as zero.

## J
- **[[Join]]**: Combining two tables by matching rows on a shared column (the key).

## K
- **[[K Number of Parameters]]**: The number of numbers a model estimates, including the starting value and the property variance.
- **[[KS Test]]**: A test of whether the residuals are spread evenly (uniformly) as expected.
- **[[Kullback-Leibler Information]]**: A measure of how much information is lost when a model stands in for the truth.

## L
- **[[Lambda (Expected Count)]]**: The Poisson's one number: the expected (average) count.
- **[[Laplace Approximation]]**: The shortcut glmer() uses to calculate the fit of a GLMM.
- **[[lapply() and sapply()]]**: Do the same thing to every item in a list.
- **[[Latitude and Longitude]]**: A point's position on Earth in degrees north and east.
- **[[Least Squares]]**: Picking the line that makes the squared leftovers as small as possible.
- **[[left_join()]]**: Add matching columns from a second table, keeping every row of the first.
- **[[librarian and shelf()]]**: Installs packages if needed and loads them, in one line.
- **[[Likelihood]]**: How probable the observed data are, if certain parameter values were true.
- **[[Linear Model]]**: Fitting a straight line: y = starting value + slope × x + random error.
- **[[Linear Predictor]]**: The sum of the starting value and all the effects, on the log scale.
- **[[Link Function]]**: The function that connects the expected count to the sum of effects.
- **[[lme4 and glmer()]]**: The lme4 package (Bates et al. 2015) and its function for fitting mixed count models.
- **[[Log Link]]**: The model works on log(expected count), so predictions stay positive and effects multiply.
- **[[Log-Likelihood]]**: The log of the likelihood; higher (closer to zero) means a better fit.
- **[[Logarithm]]**: The opposite of exp: it turns multiplying into adding.
- **[[Loggerhead Shrike]]**: A songbird of open country that hunts like a small hawk and stores prey on thorns.
- **[[Logical Operators]]**: ! means NOT and & means AND.

## M
- **[[Map Projection]]**: Converting latitude and longitude into flat x-y coordinates in meters.
- **[[Maximum Likelihood]]**: Choosing the parameter values that make the observed data most likely.
- **[[MCMC]]**: A method that draws thousands of samples from the posterior.
- **[[Mean]]**: Add up the values and divide by how many there are.
- **[[Membership Operator]]**: Asks whether each value is in a given set.
- **[[Missing Value (NA)]]**: A blank where a value should be; R writes it as NA.
- **[[Model Assumptions]]**: The conditions that must hold for a model's results to be trustworthy.
- **[[Model Averaging]]**: Combining the estimates from several models, weighted by their Akaike weights.
- **[[Model Diagnostics]]**: Checks of whether the best model's assumptions hold.
- **[[Model Formula]]**: "Response ~ predictors": the model's structure written as text.
- **[[Model M1 Cover]]**: Tree cover and scrub cover within 50 m, plus wind, sky and property.
- **[[Model Matrix]]**: The table of predictor values (plus a column of 1s) used to calculate predictions.
- **[[Model Selection]]**: Choosing among models by balancing how well they fit against how complicated they are.
- **[[model.sel()]]**: A MuMIn function that makes a ranking table of models by AICc.
- **[[Models M2a to M2c]]**: Spatial covariance at one window size alone, plus wind, sky and property.
- **[[Models M3a to M3c]]**: Spatial covariance at one window plus tree and scrub cover, plus wind, sky and property.
- **[[Moran's I]]**: A measure of how similar nearby values are; 0 means no similarity.
- **[[Multi-Species Occupancy Model]]**: An occupancy model for all species at once.
- **[[mutate()]]**: Add new columns or change existing ones.

## N
- **[[n(), n_distinct() and first()]]**: Count rows; count different values; take the first value.
- **[[N-Mixture Model]]**: A model that estimates how many animals are present from repeated counts, allowing for missed ones (Royle 2004).
- **[[National Wildlife Refuge]]**: Federal land managed by the U.S. Fish and Wildlife Service for wildlife.
- **[[Negative Binomial Distribution]]**: A count distribution with extra spread, used when counts are more variable than Poisson.
- **[[No Pooling]]**: Estimating each group completely separately.
- **[[Nonlinearity]]**: An effect that is curved rather than straight on the model's scale.
- **[[Normal Distribution]]**: The symmetric bell-shaped curve, described by an average and an SD.
- **[[Northern Bobwhite]]**: A small ground-living quail of grassland mixed with shrubs.
- **[[Null Model (M0)]]**: The model with no habitat: just wind, sky and the property baselines.

## O
- **[[Object]]**: Anything stored in R under a name: a number, a table, a fitted model.
- **[[Observer]]**: The person or people who did the count, recorded by initials.
- **[[Occupancy Model]]**: A model that separates the chance a species is present from the chance it is detected.
- **[[Occupancy Probability (psi)]]**: The chance that a species really is present at a site.
- **[[Optimizer]]**: The search method the computer uses to find the best-fitting model numbers.
- **[[Outlier Test]]**: A test of whether too many points fall outside all the simulated values.
- **[[Overdispersion]]**: Counts that are more spread out than a Poisson model expects.
- **[[Overfitting]]**: A model so complex that it fits the random noise in this data set and predicts new data badly.

## P
- **[[p-value]]**: z
- **[[Package]]**: A bundle of extra R functions written by others.
- **[[Parameter]]**: An unknown number in a model that is estimated from the data.
- **[[Parsimony]]**: Prefer the simplest model that explains the data well.
- **[[Partial Pooling]]**: Each group's estimate is a compromise between its own data and the overall average.
- **[[paste() and as.formula()]]**: paste() joins pieces of text; as.formula() turns text into a model formula.
- **[[Pearson Residual]]**: (observed − expected) divided by the square root of expected.
- **[[Per-SD Effect]]**: An effect given per one standard deviation of a predictor.
- **[[Percent Cover]]**: How much of the ground a plant type covers, seen from above.
- **[[Perennial Forb and Grass Cover]]**: The satellite map layer for long-lived grasses and wildflowers; the "grass" in spatial covariance.
- **[[Pipe Operator]]**: Sends the result on the left into the function on the right. Read it as "then".
- **[[pivot_longer()]]**: Turn several columns into rows (wide to long format).
- **[[Pixel]]**: The smallest square of a satellite map, here 30 m by 30 m.
- **[[png() and dev.off()]]**: Open an image file, draw into it, then close and save it.
- **[[Point Count]]**: A bird survey where an observer stands at a fixed spot for a set time and records every bird seen or heard.
- **[[Point-Visit]]**: One survey of one point on one day.
- **[[Poisson Distribution]]**: The standard distribution for counts; one number, λ, is both its average and its variance.
- **[[Posterior]]**: What seems plausible about a number after combining the prior and the data.
- **[[Prediction Curve and Confidence Band]]**: The model's predictions across the range of one habitat measure, with a 95% band.
- **[[Prior]]**: What seems plausible about a number before seeing the data.
- **[[Probability]]**: A number from 0 to 1 that says how likely something is.
- **[[Probability Distribution]]**: A rule that says how likely each possible value is.
- **[[Property]]**: One of the five wildlife areas where points were surveyed; called Site in the R code.
- **[[Property Variance]]**: The variance of the property baselines: one number for how much properties differ.
- **[[Pseudoreplication]]**: Treating repeated or linked measurements as if they were independent (Hurlbert 1984).
- **[[ptClean]]**: The final table: one row per survey point. It is the only table the models use.

## Q
- **[[QQ Plot]]**: A plot of residuals against where they should be under a perfect model; a good fit follows the diagonal line.
- **[[Quantile Regression]]**: Lines fitted to the 25th, 50th and 75th percentiles of the residuals.
- **[[Quantile Test]]**: DHARMa's test of whether the residuals drift up or down as the predictions change.

## R
- **[[R and RStudio]]**: R is a programming language for statistics; RStudio is the program you write and run R code in.
- **[[Random Effect]]**: Group differences treated as a sample from a bell curve, with one number for how much groups differ.
- **[[Random Intercept]]**: Site); Random intercept for property
- **[[Random Seed]]**: Fixes R's random numbers so simulations come out the same every time.
- **[[Random Variable]]**: A quantity whose value is not known until you measure it.
- **[[ranef()]]**: Pulls out each group's estimated baseline shift.
- **[[Rangeland Analysis Platform]]**: Satellite-based maps of plant cover, in 30 m squares, across U.S. rangelands.
- **[[Rate Ratio]]**: exp(effect): the number the expected count is multiplied by for each step of a predictor.
- **[[read_csv() and write_csv()]]**: Read a CSV file into a table; save a table as a CSV file.
- **[[README Data Dictionary]]**: A text file explaining every file and column in a project.
- **[[recode()]]**: Replace values with new labels.
- **[[Regular Expression]]**: A pattern language for finding text.
- **[[Remote Sensing]]**: Measuring the land from far away, usually with satellite or airplane images.
- **[[Repeat Visits]]**: Surveying the same point more than once in a season.
- **[[replace_na() and coalesce()]]**: Replace missing values with a chosen value.
- **[[Reproducibility]]**: Anyone can re-run the analysis and get the same numbers.
- **[[Residual]]**: The difference between what was observed and what the model expected.
- **[[Residual Degrees of Freedom]]**: Number of observations minus number of estimated parameters.
- **[[Response Variable]]**: The thing a model tries to explain or predict.
- **[[Roadside Point]]**: A survey point beside a road.
- **[[rownames_to_column()]]**: Turn row names into a normal column.
- **[[RProject]]**: A file that tells RStudio "this folder is the project".

## S
- **[[Sample and Population]]**: The data you have versus the bigger world you want to learn about.
- **[[Sample Size n]]**: The number of observations: here, 376 points.
- **[[Sampling Unit]]**: The independent unit your conclusions are about; here, the survey point.
- **[[Sanity Check]]**: A quick printed check that a step gave the expected numbers.
- **[[scale()]]**: Subtract the average and divide by the standard deviation.
- **[[Scaled Residual]]**: Where a real value falls among the model's simulated values, from 0 to 1.
- **[[Scissor-tailed Flycatcher]]**: A flycatcher with a very long forked tail, found in open country with a few perches.
- **[[Scrub Cover]]**: Percent of the area within 50 m covered by shrubs.
- **[[select() and rename()]]**: Choose, reorder or rename columns.
- **[[semi_join()]]**: Keep rows of the first table that have a match in the second, without adding columns.
- **[[Sensitivity Analysis]]**: Re-running the analysis with a different reasonable choice to see whether the conclusions change.
- **[[Session Info]]**: A record of the R and package versions used.
- **[[Shrinkage]]**: Pulling group estimates toward the overall average, more so for groups with little data.
- **[[Simulation]]**: Making artificial data from a model to see what it predicts.
- **[[Singular Fit]]**: A fit where a variance comes out as exactly zero (or another edge value).
- **[[Skewness]]**: A lopsided distribution with a long tail on one side.
- **[[Sky Code]]**: Sky condition code: 0 clear, 1 partly cloudy, 2 overcast, 4 fog or smoke, 5 drizzle.
- **[[Slope]]**: How much the prediction changes for each one-unit increase in a predictor.
- **[[Smooth Term]]**: A flexible curve estimated from the data, kept from wiggling too much.
- **[[source()]]**: Run another R script from inside this one.
- **[[Spatial Autocorrelation]]**: Nearby points being more alike than the model expects.
- **[[Spatial Covariance]]**: Covariance between tree cover and grass cover across the pixels in a window around a point.
- **[[Spatial Scale]]**: The size of the area you look at when you measure something.
- **[[Spearman's Rank Correlation]]**: A correlation calculated on ranks, so a few extreme values don't dominate.
- **[[Specialist Species]]**: A species that needs one particular kind of habitat.
- **[[Species and Scientific Names]]**: A species is a kind of organism whose members can breed with each other; each has a two-part scientific name.
- **[[Species Richness]]**: The number of different species at a place.
- **[[Standard Deviation]]**: The square root of the variance: the typical distance from the average, in the original units.
- **[[Standard Error]]**: How much an estimate would change from one sample to another.
- **[[Standardization (z-score)]]**: Rescaling a variable so its average is 0 and its standard deviation is 1.
- **[[Statistical Model]]**: A description of how data come about: an expected pattern plus random scatter.
- **[[Stepwise Selection]]**: Choosing models in rounds, building each round on the winners of the last.
- **[[Stochastic Part]]**: The part of a model that says how real observations scatter around the expected value.
- **[[str_trim() and str_extract()]]**: Remove spaces from the ends of text; pull out the part of text matching a pattern.
- **[[Stray Spaces in Codes]]**: Invisible spaces in text codes that make one category look like two.
- **[[summary() and coefficients]]**: summary() prints a model's estimates, standard errors, z and p; vcov() gives the uncertainty table.
- **[[Survey Point]]**: A fixed spot where point counts are done; the unit of study in this project.
- **[[Survey Round]]**: Whether a visit was the first, second or third of the season.

## T
- **[[table()]]**: Count how often each value appears.
- **[[The Five Properties]]**: The five Arkansas properties and how they differ.
- **[[tibble()]]**: Make a new table.
- **[[Tidy Data]]**: A table where each column is one variable and each row is one observation.
- **[[tidyverse]]**: A family of R packages for reading, cleaning and plotting data, all in one style.
- **[[Tobler's First Law]]**: "Everything is related to everything else, but near things are more related than distant things" (Tobler 1970).
- **[[Tree Avoidance]]**: The habit of grassland specialist birds of staying away from trees and edges.
- **[[Tree Cover]]**: Percent of the area within 50 m of a point covered by woodland or forest.
- **[[Tree-Grass Boundary]]**: A place where trees and grass are clearly separated; shows up as negative spatial covariance.
- **[[tryCatch()]]**: Try some code, and do something else if it fails.
- **[[Two-Unit Rule]]**: Models within about 2 AICc points of the best are treated as about equally good.

## U
- **[[Underdispersion]]**: Counts that are less spread out than a Poisson model expects.
- **[[Uniform Distribution]]**: Every value in a range equally likely; a flat shape.
- **[[Uninformative Parameter]]**: An extra ingredient that adds little but still leaves its model close to the best.
- **[[Unit of Analysis]]**: What one row of a table stands for.
- **[[USGS Data Release]]**: The public U.S. Geological Survey data set behind the project.

## V
- **[[VarCorr()]]**: Pulls the random-effect variances out of a fitted model.
- **[[Variance]]**: A measure of how spread out values are: the average squared distance from the mean.
- **[[Variance-Covariance Matrix]]**: A table of how uncertain each estimated effect is and how their uncertainties are related.
- **[[Vector]]**: A list of values of the same type, made with c().

## W
- **[[Wald Interval]]**: A confidence interval calculated as estimate ± 1.96 standard errors.
- **[[Wind (Beaufort Scale)]]**: Wind strength code: 0 calm, 1 light air, 2 light breeze, 3 gentle breeze.
- **[[Window Size]]**: The square of pixels around a point used to calculate spatial covariance.
- **[[Woody Encroachment]]**: Trees and shrubs spreading into grassland when fire and grazing stop.
- **[[Writing Functions]]**: Making your own function so a set of steps can be reused.

## Z
- **[[z-value]]**: The estimate divided by its standard error.

---
*Map:* [[Start Here]] · [[Learning Path]]
