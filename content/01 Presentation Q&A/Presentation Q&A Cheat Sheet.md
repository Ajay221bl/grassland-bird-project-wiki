---
title: "Presentation Q&A Cheat Sheet"
type: question
tags:
  - question
  - cheat-sheet
description: "Every spoken answer on one page, for the night before the presentation."
---

Every **Say this** answer from the [[MOC - Presentation Q&A|question bank]], in order, on one page. Read it out loud once. Click a question for follow-up answers. New to the project? Do the [[Crash Course]] first.

> [!tip] Numbers to know
> - **376** survey points on **5** properties, about **3 visits** each; **8** models chosen in advance, ranked with **AICc** (lower is better)
> - All species: best model weight **0.97**; the property-only model was **29.5** AICc points behind
> - Grassland specialists: best model weight **0.58** (cover-only model 0.24); property-only **42.7** behind
> - Grassland specialists: **35% fewer** per step of tree cover (one step = 35 percentage points); about **1.2 → 0.35** species from no trees to full tree cover
> - All species: **6% more** per step toward a sharper woods-grass edge; **5% more** per step of tree cover and of scrub cover; **17% fewer detected** per step of wind
> - Habitat explained about **half** of the differences between properties (**52%** all species, **58%** specialists)
> - Checks: spread ratios **0.73** and **0.61** (data tighter than Poisson, so results are cautious); nearby-point similarity (Moran's I) **0.050** and **0.042**, small

## [[Q01 Project in one minute|What is your project about, in one minute?]]
> Grassland birds are declining, partly because trees are spreading into grasslands. I asked whether the number of bird species at a survey point depends more on the habitat around that point or on which of five Arkansas properties it is on. I combined three visits per point into one count, used a count model that gives each property its own baseline, and compared eight models I chose in advance. Habitat won clearly. All species together were slightly higher near trees and woods-grass edges, while the six declining grassland species dropped by about a third for each step of tree cover. Habitat explained about half of the differences between properties.

## [[Q02 Why does this matter|Why does this question matter?]]
> North American grassland birds have lost more than half of their numbers since 1970, faster than almost any other group of birds. Two causes stand out: grassland turned into cropland, and trees spreading into the grassland that is left. If managers know whether local habitat or the property as a whole drives bird diversity, they know where to put their effort.

## [[Q03 What were your hypotheses|What were your hypotheses?]]
> I had two competing ideas. H1, property: the number of species differs between properties for reasons beyond the habitat I measured, like management history. H2, habitat: the number of species depends on the habitat around each point, and properties only look different because their habitat differs. I also asked, without a prediction, at which distance around the point habitat matters most.

## [[Q04 What is the main finding|What is your main finding?]]
> Local habitat explained the number of species far better than property alone. All species together were highest where trees and grass met in a clear edge at the largest scale, and rose slightly with tree and scrub cover. The six grassland specialists did the opposite: about 35% fewer for each step of tree cover within 50 meters. Adding habitat explained roughly half of the differences between properties.

## [[Q05 Where do the data come from|Where do your data come from?]]
> From a public U.S. Geological Survey data release by Roberts, Berry and DeGregorio (2025), which goes with the Berry et al. (2026) paper in the journal Ecosphere. It has 7,742 bird records of 89 species at 416 survey points on five Arkansas properties, counted in 2022 and 2023, plus a habitat file with tree cover, scrub cover and a satellite measure of tree-grass pattern for each point.

## [[Q06 Why one row per point|Why did you combine the three visits into one row per point?]]
> Because the survey point is what I am studying. Habitat is measured once per point, and three visits to the same point share the same habitat and the same birds, so they are not independent. Treating 1,128 visits as separate evidence would pretend I had three times more information than I do. Combining them fixes that, and it also catches more species, because a single visit misses many.

## [[Q07 Why exclude fly-overs|Why did you exclude birds that only flew over?]]
> A bird that only flies over may just be passing between two other places. It says little about the habitat at the point. So a species counts at a visit only if at least one bird was recorded on the ground, in a distance band. That removed 119 fly-over-only records, mostly Chimney Swifts, Turkey Vultures, crows and swallows.

## [[Q08 Why drop 40 points|Why did you drop 40 points, and does it bias the results?]]
> Forty of the 416 points were missing a habitat value, mostly because flooded areas were blanked out of the satellite images. AICc can only compare models fit to exactly the same data, so every model uses the same 376 complete points. The risk is that flooded areas are different, so my sample may lean a little toward drier points. Holla Bend lost the most, 22 of 84 points. I state this as a limitation.

## [[Q09 What is spatial covariance|What is spatial covariance, in plain words?]]
> Take a square of 30-meter satellite pixels around the point. For each pixel you know the percent tree and percent grass. Spatial covariance asks whether those two go up and down together across the square. Strongly negative means trees and grass are separated, like a block of woods next to an open field: a sharp edge. Near zero means no pattern, which can mean an open grassland with hardly any trees. Positive means trees and grass are mixed together, like a savanna.

## [[Q10 Why both spatial covariance and tree cover|Why use both spatial covariance and tree cover?]]
> They measure different things. Tree cover within 50 meters is how much tree is right next to the point. Spatial covariance is how trees and grass are arranged across a wider square. They were only weakly related, with correlations between −0.24 and −0.39, so they can be in the same model without competing for the same information.

## [[Q11 Why three window sizes|Why did you test three window sizes?]]
> Because birds may respond to habitat at different distances, and I did not know which distance matters. The squares are 90, 270 and 810 meters on a side, which is 0.81, 7.29 and 65.61 hectares. I gave each size its own model and let AICc say which fits best, instead of guessing.

## [[Q12 Why two responses|Why two responses, all species and focal species?]]
> Because trees help some birds and hurt others. Seven of the ten most widespread species at my points are edge, shrub or woodland birds, so a count of all species is mostly a count of those. The six focal species are the declining grassland specialists from Berry et al. (2026). Looking at both separates the two stories.

## [[Q13 Why Poisson|Why a Poisson model and not ordinary regression?]]
> The number of species is a count. Counts are whole numbers, never negative, and they spread out more as the average gets bigger. An ordinary straight-line regression can predict negative counts and assumes the spread is always the same. A Poisson model is built for counts: its predictions stay positive and its effects come out as percentages.

## [[Q14 Why switch to a property random intercept|Why did you switch from a point random intercept to (1]]
> In the Project Report each visit was a row, and I gave each point its own baseline to handle repeat visits. Dr. Roberts pointed out a bigger problem: points on the same property are more alike than points on different properties. So I combined each point's visits into one row, which removes the visit problem completely, and gave each property its own baseline instead. Now habitat is tested on top of whatever makes a whole property different.

## [[Q15 Why random not fixed|Why is property a random effect and not a fixed effect?]]
> I am not asking which of these five properties is best. I am asking how much properties differ in general, and how much of that difference habitat explains. A random intercept gives exactly that: one number for how much properties differ. When I add habitat, that number shrinks, and the shrinkage is my answer: 52% for all species and 58% for focal species.

## [[Q16 Are five levels enough|Aren't five properties too few for a random effect?]]
> Five is on the low side, and I say so. How much properties differ, estimated from only five, is rough, so I present the 52% as "roughly half", not as an exact number. But ignoring property would treat all 376 points as independent and make me overconfident. The random intercept is the honest choice even if the estimate is imprecise. And all models fitted cleanly.

## [[Q17 How do you read a rate ratio|How do you read a rate ratio?]]
> A rate ratio is the number the expected count gets multiplied by for each step up in a predictor. One means no effect. 0.94 means 6% fewer species per step. 0.65 means 35% fewer. Steps multiply: two steps of tree cover give 0.65 times 0.65, about 0.42, so 58% fewer grassland specialists.

## [[Q18 Why standardize|Why did you standardize the habitat measures? What does "per SD" mean?]]
> The habitat measures are on very different scales: tree cover goes from 0 to 100 percent, spatial covariance from about −1,200 to +185. I turned each into a z-score, which says how many standard deviations a point is above or below average. That makes the effects comparable, makes the starting value describe an average point, and helps the computer fit the model. "Per SD" means per one standard deviation across my 376 points.

## [[Q19 Why wind and sky|Why include wind and sky, and why their averages?]]
> Wind and sky do not change which birds live at a point. They change how many birds the observer detects. Putting them in every model means habitat is compared as if all points had the same weather, so the comparison is about habitat, not weather. Because each point is one row, I used the average over its three visits.

## [[Q20 Why AICc|What is AICc, why AICc instead of AIC, and did it change anything?]]
> AICc is a score for each model: how badly it fits, plus a penalty for every extra ingredient. Lower is better. The "c" adds a correction for small samples, which grows when a model has many ingredients compared with the amount of data. Dr. Roberts asked for it. With 376 points and at most seven ingredients, the correction is tiny, 0.1 to 0.3 points, so AICc and AIC rank my models the same way. It costs nothing and protects you when data are scarce.

## [[Q21 Why not p-values or stepwise|Why compare models instead of using p-values or stepwise selection?]]
> My hypotheses are competing explanations, so I compared them as competing models, written down in advance and ranked once. A p-value only asks whether one effect is zero. Stepwise selection, which I used in the Report, builds later models from the winners of earlier rounds on the same data, so the final model inherits that luck and looks better than it really is. Dr. Roberts pointed that out, and I fixed it.

## [[Q22 Why is the focal best model unclear|Why is the best focal model unclear?]]
> For the grassland specialists, M3a ranked first, but the cover-only model M1 was only 1.8 AICc points behind. M3a is M1 plus one extra ingredient, spatial covariance in the small square, and that ingredient's range just touches one: 1.15, from 0.99 to 1.34. So the data cannot pick a single best focal model. But they are very clear about tree cover: 0.65 in M3a and 0.63 in M1, about 35% fewer per step either way.

## [[Q23 What does a weight of 0.97 mean|What does an Akaike weight of 0.97 mean?]]
> Read it as the chance that M3c is the best of my eight models for these data. The weights come from the AICc gaps and add up to one across the eight models. M3c has 97% of the support; it is about 66 times better supported than the runner-up. The weight is always relative to the models I compared: a model I did not include gets no weight.

## [[Q24 Why not all three scales in one model|Why not put all three window sizes in one model?]]
> The three squares overlap: the big ones contain the small ones, so their values are correlated, up to 0.76. Correlated measures in one model fight over the same information, their estimates become unstable and their uncertainty balloons. So each model has one window size, and comparing the models tells me which size fits best.

## [[Q25 Why does M2a do worse than the null|How can adding a predictor make a model worse than the property-only model?]]
> Adding spatial covariance in the small square to the property-only model improved the fit only a tiny bit. Each new ingredient costs about 2 AICc points. An ingredient has to improve the fit by more than it costs. This one didn't, so M2a ended slightly worse than the property-only model, 1,922.3 versus 1,920.5. That is AICc doing its job.

## [[Q26 What does 52 percent mean|What does "habitat explained 52% of the property variance" mean?]]
> In the property-only model, there is one number for how much properties differ from each other, the property variance. When I add habitat, that number falls from 0.0169 to 0.0081 for all species, a 52% drop, and from 0.216 to 0.090 for the grassland specialists, a 58% drop. So roughly half of what looked like "the property" was really habitat. Because it is estimated from only five properties, I call it roughly half.

## [[Q27 Why do the two responses react oppositely to trees|Why do all species and focal species respond oppositely to trees?]]
> Because most birds at my points are not grassland birds. Indigo Bunting, Northern Cardinal, American Crow and Yellow-breasted Chat are among the most common. Where woods meet grass, a point picks up woodland and shrub birds on top of the grassland ones, so the total goes up. But grassland specialists avoid trees and edges, so they go down. Same trees, opposite effects.

## [[Q28 Why does the best scale differ|Why is the best window 810 m for all species but 90 m for focal species?]]
> For all species, the wider landscape matters: woodland several hundred meters away adds woodland birds to the count, and the largest square reaches about the 400 m distance to which birds were counted. For the grassland specialists the smallest square ranked best, which fits the idea that they use small open patches. But that result is weak: the cover-only model was within 2 points and the spatial covariance range touched one. Tree cover is the clear focal result.

## [[Q29 Your data are underdispersed|Your data are underdispersed. Is a Poisson model still OK?]]
> Yes, and I checked. The number of species is naturally less spread out than a Poisson model expects, because it is a sum of yes-or-no outcomes: each species is either found or not. My spread-to-average ratios were 0.73 and 0.61, below the expected 1. That makes the Poisson model too cautious: its uncertainty ranges are wider than they need to be, so my clear results are if anything even clearer. To be sure, I refit all models with a generalized Poisson, which allows tighter spread, and the rankings were the same.

## [[Q30 Why not negative binomial|Why not use a negative binomial model?]]
> A negative binomial model adds extra spread. It is the fix for data that are more spread out than Poisson. My data were less spread out than Poisson, so a negative binomial would not help; it would just fall back to Poisson. The right tool for tight data is one whose spread can be smaller than the average, like the generalized Poisson I used as a check.

## [[Q31 Is there spatial autocorrelation|Is there spatial autocorrelation, and does it matter?]]
> Yes, a little. Moran's I, a measure of how similar nearby points are, was 0.050 for all species and 0.042 for focal species, where 0 means none. That is small, though statistically clear. Nearby points on the same property share a bit more than my habitat measures capture. It makes my uncertainty ranges slightly too narrow, which is the opposite of the underdispersion effect, so the two partly cancel. The fix would be a model with a smooth map term, a GAM.

## [[Q32 Why not occupancy models|Your richness ignores missed birds. Why not occupancy models?]]
> That's right: I counted species detected, not species truly present, and occupancy models are the gold standard for fixing that. Dr. Roberts made the same point on my Final Draft and said the course approach was acceptable. I reduced the problem by combining three visits and putting wind and sky in every model. The data show why it matters: most species at a point were detected on only one of the three visits. Occupancy modeling is my clear next step.

## [[Q33 What does the DHARMa hump mean|What do the DHARMa plots show?]]
> DHARMa checks a model by simulating 250 fake data sets from it and asking where each real point falls among its fakes. If the model is right, the real points should be spread evenly among the fakes. For all species the overall fit was acceptable, but the points bunched toward the middle, which is the tight spread again, and there was a slight hump: the model under-predicts middle-range points and over-predicts at the extremes. That suggests some effect levels off instead of changing at a constant rate. A more flexible model, a GAM, would fix that.

## [[Q34 Can you say anything about properties|Property is tangled with year and dates. What can you say about properties?]]
> About the leftover differences between properties, nothing about cause, and I say so. Each property was surveyed in only one year, on its own dates, and partly by its own observers. Camp Robinson was counted in mid-May, when some migrating birds may still pass through and birds sing more. So whatever is left after habitat could be management, year, date or observer. The habitat effects are better protected, because habitat varies inside every property, so most of that evidence comes from comparing points surveyed in the same year and season.

## [[Q35 What about observers|Why didn't you include observers in the model?]]
> Because observers overlap with property. One observer surveyed all five properties, but the others worked only at the 2022 properties or only at the 2023 ones. With that layout, an observer effect cannot be separated from property and year. The property baseline absorbs the part of observer differences that lines up with property.

## [[Q36 Other limitations|What are the other limitations?]]
> Besides the property-year tangle, missed birds and the small model misfits: richness ignores how many birds there are and which species they are; 2022 habitat maps were used for 2023 surveys; sky codes are averaged as if they were numbers; spatial covariance in the small square has a few extreme points; 40 points were dropped for missing habitat; and I did not model roadside location or observers. For each, I know what it could do and what would fix it.

## [[Q37 What is a GLMM|What exactly is a GLMM, and what is your model?]]
> A generalized linear mixed model. "Generalized" because the response is a count, modeled with a Poisson. "Mixed" because it mixes fixed effects, the habitat, wind and sky, with a random effect, the property baseline. My best all-species model says: the expected number of species depends on spatial covariance at the largest square, tree cover and scrub cover, plus average wind and sky, plus a baseline for each property.

## [[Q38 Did all models converge|Did your models fit cleanly? Any singular fits?]]
> All 16 models fitted cleanly, with no warnings and no singular fits. The script records this for every model in a file called ModelConvergence.csv. In the Project Report some fits were singular, because the point baseline had zero variance for all species. The new design removed that problem.

## [[Q39 What does a confidence interval mean|What does your 95% confidence interval mean?]]
> It is the range of values that are reasonably consistent with my data. Technically, if you repeated the study many times, this method would capture the true value 95% of the time. If the whole range for a rate ratio sits below one, like 0.91 to 0.97 for spatial covariance, the data are not consistent with no effect.

## [[Q40 What would you do next|What would you do next with more time?]]
> Three things, each aimed at a known weakness. First, occupancy models, ideally for many species at once, to separate whether a species is present from whether it was detected. Second, a more flexible model, a GAM, with curved habitat effects and a smooth map term, to handle the hump and the nearby-point similarity. Third, a Bayesian version, to show honestly how uncertain the property spread is with only five properties.

## [[Q41 What should managers do|What does this mean for management?]]
> Managers trying to help declining grassland birds should not aim for the most species. Removing trees from grassland patches may lower the total number of species, because it removes woodland and edge birds, but it improves conditions for the grassland specialists. Protecting the open grassland that remains matches where the focal species were found.

## [[Q42 Isn't removing trees bad for biodiversity|If removing trees lowers the number of species, isn't that bad for biodiversity?]]
> Biodiversity is not just the number of species. The extra species at wooded edges are mostly common woodland and shrub birds that have plenty of habitat elsewhere. The six focal species are declining grassland specialists that need open land. Trading a few common edge species for the birds that are actually in trouble is a gain for conservation, even if the count drops.

## [[Q43 How would you redesign the study|How would you redesign the study?]]
> Survey every property in both years and in the same date window, rotate observers among properties, and add more properties so the property spread is estimated better. Statistics cannot separate things that always change together; only the design can. That is the biggest lesson of this project for future fieldwork.

## [[Q44 How did the project change|How did your project change since the Project Report?]]
> Four changes, all from Dr. Roberts' feedback. I ranked models with AICc instead of AIC. I wrote all eight models down in advance and compared them once, instead of choosing in two steps. I combined visits into one row per point and moved the baseline from point to property. And I checked that every model fitted cleanly, so there are no singular fits. The answer became more modest and more trustworthy.

## [[Q45 Is the code reproducible|Is your analysis reproducible?]]
> Yes. It is one R project: open the project file, run the analysis script, and it runs the cleaning script, fits all the models, and writes 11 results files and 5 figures. File paths are built with here(), so it runs on any computer. A fixed random seed makes the simulations repeat exactly, and the script saves the R and package versions. The final run matched an independent re-run to six decimal places.

## [[Q46 Which property is best for grassland birds|Which property is best for grassland birds?]]
> Just describing the data, Bald Knob: it had the least tree cover, 15% on average within 50 m, and the most focal species, 1.64 per point, even though it had the fewest species overall. Holla Bend had the fewest focal species. But I avoid saying one property is better because of the property itself, since each was surveyed in a different year and date window.

## [[Q47 Does wind mean birds leave|Wind lowered richness by 17%. Do birds leave when it's windy?]]
> Almost certainly not. Wind cannot change which birds live at a point from one morning to the next. It adds noise and moves the vegetation, so observers hear and see fewer birds. A 17% drop per step of average wind is birds being missed, which is direct evidence that I count detections, not true presence.

## [[Q48 What would Dr Roberts ask|Questions Dr. Roberts is most likely to ask]]
See the table in [[Q48 What would Dr Roberts ask]].

---
*Map:* [[MOC - Presentation Q&A]] · [[Start Here]]
