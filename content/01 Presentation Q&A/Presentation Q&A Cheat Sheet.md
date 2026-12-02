---
title: "Presentation Q&A Cheat Sheet"
type: question
tags:
  - question
  - cheat-sheet
description: "Every spoken answer on one page, for the night before the presentation."
---

Every **Say this** answer from the [[MOC - Presentation Q&A|Q&A section]], in order, on one page. Read it out loud once. Click a question for the follow-ups and the first-principles chain.

> [!tip] Numbers to know cold
> 376 points · 5 properties · 8 models per response · M3c weight 0.97, +29.5 AICc over M0 · focal: M3a 0.58 vs M1 0.24, +42.7 over M0 · spatial covariance 0.94 per SD · tree cover 1.05 (all) and 0.65 (focal) · wind 0.83 · property variance −52% and −58% · dispersion 0.73 and 0.61 · Moran's I 0.050 and 0.042

## [[Q01 Project in one minute|What is your project about, in one minute?]]
> Grassland birds are declining, partly because trees are spreading into grasslands. I asked whether the number of bird species at a survey point depends more on the habitat around that point or on which of five Arkansas properties it sits on. I combined three visits per point into one record, fit Poisson mixed models with a random intercept for property, and ranked eight models, chosen in advance, with AICc. Habitat won clearly. Total richness was highest near tree-grass edges, while the six declining grassland species dropped by about a third for each standard deviation of tree cover. Habitat explained about half of the differences among properties.

## [[Q02 Why does this matter|Why does this question matter?]]
> North American grassland birds have lost more than half of their breeding population since 1970, faster than almost any other bird group. Two causes dominate: grassland turned into cropland, and trees spreading into what is left. If managers know whether local habitat or the property as a whole drives bird diversity, they know where to put their effort.

## [[Q03 What were your hypotheses|What were your hypotheses?]]
> Two competing ideas. H1, property identity: richness differs among properties for reasons beyond the habitat I measured, such as management history. H2, local habitat: richness depends on the habitat around each point, and property differences mostly reflect that habitat. I also asked, without a prediction, which spatial scale matters most.

## [[Q04 What is the main finding|What is your main finding?]]
> Local habitat explained richness far better than property identity alone. All-species richness was highest near large-scale tree-grass boundaries and rose slightly with tree and scrub cover. The six focal grassland species did the opposite: about 35% fewer per standard deviation of tree cover within 50 m. Adding habitat removed roughly half of the variation among properties.

## [[Q05 Where do the data come from|Where do your data come from?]]
> From a public U.S. Geological Survey data release by Roberts, Berry and DeGregorio (2025), which supports the Berry et al. (2026) paper in Ecosphere. It has 7,742 detection records of 89 species at 416 survey points on five Arkansas properties, counted in 2022 and 2023, plus a habitat file with tree cover, scrub cover and satellite spatial covariance for each point.

## [[Q06 Why one row per point|Why did you combine the three visits into one row per point?]]
> Because the survey point is my sampling unit. Habitat is measured once per point, and three visits to the same point share the same habitat and the same territorial birds, so they are not independent. Treating 1,128 visits as independent would pretend I had three times more information than I do. Combining them removes that layer of pseudoreplication completely, and it also catches more species, because one visit misses many.

## [[Q07 Why exclude fly-overs|Why did you exclude birds that only flew over?]]
> A bird that only flies over may be commuting between two other places. It says little about the habitat at the point. So a species counts at a visit only if at least one individual was recorded in a distance band, on the ground. That dropped 119 fly-over-only records, mostly Chimney Swifts, Turkey Vultures, crows and swallows.

## [[Q08 Why drop 40 points|Why did you drop 40 points, and does it bias the results?]]
> Forty of the 416 points were missing a habitat value: 39 where flooded pixels were masked out of the satellite imagery and two missing land cover. AICc can only compare models fit to exactly the same rows, so every model uses the same 376 complete points. The risk is that flooded areas differ, so the sample may lean slightly toward drier points. Holla Bend lost the most, 22 of 84 points. I state this as a limitation.

## [[Q09 What is spatial covariance|What is spatial covariance, in plain words?]]
> Take a square window of 30-meter satellite pixels around the point. In each pixel you know tree cover and grass cover. Spatial covariance asks whether they move together across the window. Negative means trees and grass are separated, like a woodland edge next to open grass. Near zero means no relationship, which can mean an open grassland core. Positive means trees and grass occur together, like a savanna.

## [[Q10 Why both spatial covariance and tree cover|Why use both spatial covariance and tree cover?]]
> They measure different things. Tree cover within 50 meters is how much tree is right next to the point. Spatial covariance is how trees and grass are arranged across a wider window. They were only weakly correlated, Spearman's rho between −0.24 and −0.39, so they can share a model without fighting over the same information.

## [[Q11 Why three window sizes|Why did you test three window sizes?]]
> Because birds perceive habitat at different scales, and I did not know which one matters. The windows are 3, 9 and 27 pixels wide: 90, 270 and 810 meters on a side, or 0.81, 7.29 and 65.61 hectares. I gave each scale its own model and let AICc say which fits best, rather than guessing.

## [[Q12 Why two responses|Why two responses, all species and focal species?]]
> Because trees help some birds and hurt others. Seven of the ten most widespread species at my points are edge, shrub or woodland birds. So a count of all species is mostly a count of edge birds. The six focal species are the declining grassland specialists from Berry et al. (2026). Modeling both separates the two stories.

## [[Q13 Why Poisson|Why a Poisson model and not ordinary regression?]]
> Richness is a count. Counts are whole numbers, never negative, and their spread grows with their mean. A straight-line regression can predict negative counts and assumes constant spread. A Poisson GLM uses a count distribution and a log link, so predictions stay positive and effects act as percentages.

## [[Q14 Why switch to a property random intercept|Why did you switch from a point random intercept to (1]]
> In the Project Report each visit was a row and I used a random intercept for point to handle repeat visits. Dr. Roberts pointed out that this ignored a bigger problem: points on the same property are more alike than points on different properties. So I combined each point's visits into one row, which removes the visit layer completely, and put the random intercept on property. Now habitat is tested beyond whatever makes a whole property different.

## [[Q15 Why random not fixed|Why is property a random effect and not a fixed effect?]]
> I am not asking which of these five properties is best. I am asking how much properties differ in general, and how much of that difference habitat explains. A random intercept estimates exactly that: one variance for how much properties differ. When habitat is added, that variance shrinks, and the shrinkage is my answer, 52% for all species and 58% for focal species.

## [[Q16 Are five levels enough|Aren't five properties too few for a random effect?]]
> Five is on the low side, and I say so. A variance estimated from five groups is rough, so I present the 52% as "roughly half", not as a precise number. But the alternative, ignoring property, would treat 376 points as independent and give falsely narrow intervals. The random intercept is the honest way to account for clustering even when the variance itself is imprecise. And all fits converged with no singular fits.

## [[Q17 How do you read a rate ratio|How do you read a rate ratio?]]
> The model works on the log scale, so I exponentiate each coefficient to get a rate ratio, the factor by which expected richness is multiplied per unit of the predictor. One means no effect. 0.94 means 6% fewer species per standard deviation. 0.65 means 35% fewer. Effects compound: two standard deviations of tree cover give 0.65 times 0.65, about 0.42, so 58% fewer focal species.

## [[Q18 Why standardize|Why did you standardize the habitat covariates? What does "per SD" mean?]]
> The covariates live on very different scales: tree cover from 0 to 100 percent, spatial covariance from about −1,200 to +185. Turning each into a z-score, how many standard deviations above or below average, makes their effects directly comparable, makes the intercept describe an average point, and helps the fitting algorithm. "Per SD" means per one standard deviation across my 376 points.

## [[Q19 Why wind and sky|Why include wind and sky, and why their means?]]
> Wind and sky do not change which birds live at a point. They change how many the observer detects. Putting them in every model means habitat effects are estimated as if all points were surveyed in the same conditions, and the model comparison is about habitat, not weather. Because each point is now one row, I used the mean of its three visits.

## [[Q20 Why AICc|Why AICc instead of AIC, and did it change anything?]]
> AICc is AIC with a correction for small samples: it adds a penalty that grows when the number of parameters is large relative to the sample size. Dr. Roberts asked for it. With 376 points and at most seven parameters the correction is tiny, 0.11 to 0.30 units, so AICc and AIC rank my models the same way. Using AICc costs nothing and protects you when data are scarce.

## [[Q21 Why not p-values or stepwise|Why compare models instead of using p-values or stepwise selection?]]
> My hypotheses are competing explanations, so I compared them as competing models, written down in advance and ranked once. A p-value only asks whether one effect is zero. Stepwise selection, which I used in the Report, builds later models from the winners of earlier comparisons on the same data, so the final model inherits that luck and looks better than it is. Dr. Roberts flagged that, and I fixed it.

## [[Q22 Why is the focal best model unclear|Why is the best focal model unclear?]]
> M3a ranked first for focal species, but the cover-only model M1 was only 1.8 AICc units behind. M3a is M1 plus one term, spatial covariance at 0.81 ha, and that term's interval just overlaps one: 1.15, from 0.99 to 1.34. That is the classic uninformative-parameter pattern. So the data cannot pick a single best focal model, but they are crystal clear about tree cover: 0.65 in M3a and 0.63 in M1.

## [[Q23 What does a weight of 0.97 mean|What does an Akaike weight of 0.97 mean?]]
> Read it as the probability that M3c is the best model in my set for these data. It is computed from the AICc differences: each model gets e to the minus delta over two, and the weights are scaled to add to one. M3c is 66 times better supported than the runner-up, M3b. The weight is always relative to the set: a model I did not include gets no weight.

## [[Q24 Why not all three scales in one model|Why not put all three spatial scales in one model?]]
> The three windows are nested: the larger ones contain the smaller ones, so the measures are correlated, up to 0.76. Correlated predictors in one model fight over the same variation, their estimates become unstable and their standard errors balloon. So each model has one scale, and the comparison among models tells me which scale fits best.

## [[Q25 Why does M2a do worse than the null|How can adding a predictor make a model worse than the null?]]
> Adding spatial covariance at 0.81 ha to the null model raised the log-likelihood by only 0.16. Each new parameter costs 2 AICc units. A predictor has to improve the fit by more than it costs. This one didn't, so M2a ended slightly worse than M0, 1,922.3 versus 1,920.5. That is AICc doing its job.

## [[Q26 What does 52 percent mean|What does "habitat explained 52% of the property variance" mean?]]
> In the null model, the property random intercept has a variance that captures how much properties differ. Add habitat and that variance falls from 0.0169 to 0.0081 for all species, a 52% drop, and from 0.216 to 0.090 for focal species, a 58% drop. So roughly half of what looked like "property" was really habitat. Because it is a variance from five properties, I call it roughly half, not 52 point something.

## [[Q27 Why do the two responses react oppositely to trees|Why do all species and focal species respond oppositely to trees?]]
> Because most birds at my points are not grassland birds. Indigo Bunting, Northern Cardinal, American Crow and Yellow-breasted Chat top the list. Where woods meet grass, a point picks up woodland and shrub birds on top of the grassland ones, so total richness rises. But grassland specialists avoid trees and edges, so they decline. Same tree, two opposite effects.

## [[Q28 Why does the best scale differ|Why is the best scale 65.61 ha for all species but 0.81 ha for focal species?]]
> For all species, the wider landscape matters: woodland several hundred meters away adds woodland birds to the count, and the 65.61 ha window reaches about the 400 m distance to which birds were counted. For focal species the smallest window ranked best, which fits the idea that grassland specialists use small cores. But that result is weak: the cover-only model was within 2 units and the spatial covariance interval overlapped one. Tree cover is the clear focal result.

## [[Q29 Your data are underdispersed|Your data are underdispersed. Is a Poisson model still OK?]]
> Yes, with a caveat I checked. Richness is naturally underdispersed: it is a sum of yes-or-no outcomes, each species found or not, so its variance is smaller than its mean. My dispersion ratios were 0.73 and 0.61. A Poisson model then overstates uncertainty, so its intervals are too wide and my results are conservative. To be sure, I refit all models with a generalized Poisson that models the underdispersion, and the rankings were identical.

## [[Q30 Why not negative binomial|Why not use a negative binomial model?]]
> A negative binomial adds extra spread. It is the fix for overdispersion, counts more variable than Poisson. My counts were less variable than Poisson, so a negative binomial could only make things worse; it would collapse back toward Poisson. The right tool for underdispersion is a distribution whose variance can shrink below the mean, such as the generalized Poisson I used as a check, or Conway-Maxwell-Poisson.

## [[Q31 Is there spatial autocorrelation|Is there spatial autocorrelation, and does it matter?]]
> Yes, weak but statistically clear. Moran's I of the residuals was 0.050 for all species and 0.042 for focal species, against an expectation of about −0.003, with p below 0.001. Nearby points within a property share a little more than my predictors capture. That makes my intervals slightly too narrow, the opposite direction from underdispersion, so the two partly offset each other. The fix would be a spatial smooth in a GAM.

## [[Q32 Why not occupancy models|Your richness ignores imperfect detection. Why not occupancy models?]]
> That's right, observed richness counts species detected, not species present, and occupancy models are the gold standard for that. Dr. Roberts made the same point on my Final Draft and said the course approach was acceptable. I reduced the problem by combining three visits and putting wind and sky in every model. The data show why it matters: most species at a point were detected on only one of three visits. Occupancy modeling is my clear next step.

## [[Q33 What does the DHARMa hump mean|What do the DHARMa residual plots show?]]
> DHARMa simulates 250 new data sets from the fitted model and asks where each real observation falls among its simulations. If the model is right, those positions are uniform. My all-species residuals were uniform overall, KS p = 0.11, but bunched toward the middle, which is the underdispersion, and the middle quantile line formed a hump: the model under-predicts mid-range points and over-predicts at the extremes. A straight line on the log scale cannot bend, so some effect probably levels off. Smooth terms in a GAM would fix that.

## [[Q34 Can you say anything about properties|Property is confounded with year and dates. What can you say about properties?]]
> About the leftover differences among properties, nothing causal, and I say so. Each property was surveyed in only one year and its own date window, and partly by its own observers. Camp Robinson was counted in mid-May, when migrants may still pass through and birds sing more. So whatever differs after habitat could be management, year, date or observer. The habitat effects are better protected, because habitat varies within every property, so most of that evidence comes from comparing points surveyed in the same year and season.

## [[Q35 What about observers|Why didn't you model observer effects?]]
> Because observers overlap with property. One observer, LLB, surveyed all five properties, but others worked only at the 2022 properties or only at the 2023 ones. With that layout an observer effect cannot be separated from property and year. The property random intercept absorbs the part of observer differences that lines up with property.

## [[Q36 Other limitations|What are the other limitations?]]
> Besides confounding, detection and the two diagnostic issues: richness ignores abundance and identity; 2022 cover maps were used for 2023 surveys; sky codes are averaged as numbers; spatial covariance at 0.81 ha is skewed, with a few extreme points; 40 points were dropped for missing habitat; and I did not model roadside location or observers. For each, I know what it could do and what would fix it.

## [[Q37 What is a GLMM|What exactly is a GLMM, and what is your model?]]
> A generalized linear mixed model. "Generalized" because the response is a Poisson count with a log link. "Mixed" because it mixes fixed effects, the habitat, wind and sky slopes, with a random effect, the property intercept. My best all-species model says: log expected richness equals an intercept, plus spatial covariance, tree cover and scrub cover, plus mean wind and sky, plus a property deviation drawn from a normal distribution.

## [[Q38 Did all models converge|Did your models converge? Any singular fits?]]
> All 16 Poisson models converged with no singular fits and no warnings. The script records this for every model in ModelConvergence.csv. In the Project Report some fits were singular, because the point random intercept had zero variance for all-species richness. The new design removed that problem.

## [[Q39 What does a confidence interval mean|What does your 95% confidence interval mean?]]
> It is the range of values reasonably consistent with my data. Technically, the method captures the true value in 95% of repeated samples. I build it as the estimate plus or minus 1.96 standard errors on the log scale and then exponentiate. If the whole interval for a rate ratio sits below one, like 0.91 to 0.97 for spatial covariance, the data are not consistent with no effect.

## [[Q40 What would you do next|What would you do next with more time?]]
> Three things, each aimed at a known weakness. First, occupancy models, ideally multi-species, to separate presence from detection. Second, a generalized additive model with smooth habitat effects and a spatial smooth of the coordinates, to handle the hump and the spatial autocorrelation. Third, a Bayesian version, to get honest uncertainty for the property variance from only five properties.

## [[Q41 What should managers do|What does this mean for management?]]
> Managers conserving declining grassland birds should not aim for the most species. Removing trees from grassland patches may lower total richness, because it removes woodland and edge birds, while improving conditions for the grassland specialists. Protecting the open cores that remain is consistent with where the focal species were found.

## [[Q42 Isn't removing trees bad for biodiversity|If removing trees lowers species richness, isn't that bad for biodiversity?]]
> Biodiversity is not just the number of species. The extra species at wooded edges are mostly common woodland and shrub birds that have plenty of habitat elsewhere. The six focal species are declining grassland specialists that need open land. Trading a few common edge species for the birds that are actually in trouble is a gain for conservation, even if the species count drops.

## [[Q43 How would you redesign the study|How would you redesign the study?]]
> Survey every property in both years and within the same date window, rotate observers among properties, and add more properties so the property variance is better estimated. Statistics cannot separate things that always change together; only the design can. That is the most important lesson of the project for future fieldwork.

## [[Q44 How did the project change|How did your project change since the Project Report?]]
> Four changes, all from Dr. Roberts' feedback. I ranked models with AICc instead of AIC. I wrote all eight models down in advance and compared them once, instead of selecting in two steps. I combined visits into one row per point and moved the random intercept from point to property. And I recorded convergence for every model, so there are no singular fits. The answer became more modest and more trustworthy.

## [[Q45 Is the code reproducible|Is your analysis reproducible?]]
> Yes. It is one R project: open the .Rproj, run the analysis script, and it sources the wrangling script, fits all models, and writes 11 results files and 5 figures. File paths are built with here(), so it runs on any computer. A random seed fixes the simulations, and the script writes the R and package versions to SessionInfo.txt. The final run matched an independent re-run to six decimal places.

## [[Q46 Which property is best for grassland birds|Which property is best for grassland birds?]]
> Descriptively, Bald Knob: it had the least tree cover, 15% on average within 50 m, and the most focal species, 1.64 per point, even though it had the fewest species overall. Holla Bend, with the most tree cover, had the fewest focal species. But I avoid ranking properties causally, because each was surveyed in a different year and date window.

## [[Q47 Does wind mean birds leave|Wind lowered richness by 17%. Do birds leave when it's windy?]]
> Almost certainly not. Wind cannot change which birds hold territories at a point from one morning to the next. It adds noise and moves vegetation, so observers hear and see fewer birds. A 17% drop per step of mean wind is birds being missed, which is direct evidence that richness counts detections, not presence.

## [[Q48 What would Dr Roberts ask|Questions Dr. Roberts is most likely to ask]]
See the table in [[Q48 What would Dr Roberts ask]].

---
*Map:* [[MOC - Presentation Q&A]] · [[Start Here]]
