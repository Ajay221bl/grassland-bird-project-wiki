---
title: "MOC - Presentation Q&A"
type: moc
tags:
  - moc
description: "Every question you might get after the presentation, with a spoken answer and the first-principles chain behind it."
---

**Presentation: Thursday, December 3.** 5 to 7 minutes, then 2 minutes of questions, mostly on methods and results.

How to use this section:
1. Tonight, read the [[Presentation Q&A Cheat Sheet]]: every spoken answer on one page.
2. Then read [[Q48 What would Dr Roberts ask]]: the questions his written feedback points to.
3. For any answer you can't explain in your own words, open the question and follow its chain of links down to the atomic notes.

Each question note has: **Say this** (a spoken answer, about 30 seconds), **If they push** (follow-ups), **The chain underneath** (links to the concepts), and the numbers to have ready.

## The big picture
- [[Q01 Project in one minute|What is your project about, in one minute?]]: The one-minute story of the whole project, ready to say out loud.
- [[Q02 Why does this matter|Why does this question matter?]]: Why grassland birds and trees are worth a study.
- [[Q03 What were your hypotheses|What were your hypotheses?]]: H1 property identity versus H2 local habitat, plus the scale question.
- [[Q04 What is the main finding|What is your main finding?]]: Habitat beats property identity, and trees push the two bird groups in opposite directions.

## Data and design
- [[Q05 Where do the data come from|Where do your data come from?]]: The USGS data release behind the project.
- [[Q06 Why one row per point|Why did you combine the three visits into one row per point?]]: The sampling unit question, and the switch after the Project Report.
- [[Q07 Why exclude fly-overs|Why did you exclude birds that only flew over?]]: The ground rule for counting a species.
- [[Q08 Why drop 40 points|Why did you drop 40 points, and does it bias the results?]]: Complete-case analysis and the same-rows rule.
- [[Q09 What is spatial covariance|What is spatial covariance, in plain words?]]: The satellite measure of whether trees and grass are separated.
- [[Q10 Why both spatial covariance and tree cover|Why use both spatial covariance and tree cover?]]: Amount versus arrangement.
- [[Q11 Why three window sizes|Why did you test three window sizes?]]: The scale question: 0.81, 7.29 and 65.61 ha.
- [[Q12 Why two responses|Why two responses, all species and focal species?]]: Total richness versus the species of conservation concern.

## The model
- [[Q13 Why Poisson|Why a Poisson model and not ordinary regression?]]: Counts need a count distribution.
- [[Q14 Why switch to a property random intercept|Why did you switch from a point random intercept to (1]]
- [[Q15 Why random not fixed|Why is property a random effect and not a fixed effect?]]: What a random intercept buys you.
- [[Q16 Are five levels enough|Aren't five properties too few for a random effect?]]: The honest answer about a variance from five groups.
- [[Q17 How do you read a rate ratio|How do you read a rate ratio?]]: Turning a log-scale coefficient into a percentage.
- [[Q18 Why standardize|Why did you standardize the habitat covariates? What does "per SD" mean?]]: z-scores and comparable effects.
- [[Q19 Why wind and sky|Why include wind and sky, and why their means?]]: Detection covariates.
- [[Q37 What is a GLMM|What exactly is a GLMM, and what is your model?]]: The model written out.
- [[Q38 Did all models converge|Did your models converge? Any singular fits?]]: Convergence and the old singular fits.
- [[Q39 What does a confidence interval mean|What does your 95% confidence interval mean?]]: Reading an interval honestly.

## Model selection
- [[Q20 Why AICc|Why AICc instead of AIC, and did it change anything?]]: The small-sample correction.
- [[Q21 Why not p-values or stepwise|Why compare models instead of using p-values or stepwise selection?]]: Information-theoretic inference with an a priori set.
- [[Q22 Why is the focal best model unclear|Why is the best focal model unclear?]]: M3a versus M1 and the uninformative-parameter trap.
- [[Q23 What does a weight of 0.97 mean|What does an Akaike weight of 0.97 mean?]]: Relative support within the candidate set.
- [[Q24 Why not all three scales in one model|Why not put all three spatial scales in one model?]]: Collinearity.
- [[Q25 Why does M2a do worse than the null|How can adding a predictor make a model worse than the null?]]: The AICc penalty at work.

## Results
- [[Q26 What does 52 percent mean|What does "habitat explained 52% of the property variance" mean?]]: Reading the drop in the random-intercept variance.
- [[Q27 Why do the two responses react oppositely to trees|Why do all species and focal species respond oppositely to trees?]]: Edges add generalists, trees repel specialists.
- [[Q28 Why does the best scale differ|Why is the best scale 65.61 ha for all species but 0.81 ha for focal species?]]: Landscape versus small cores.
- [[Q46 Which property is best for grassland birds|Which property is best for grassland birds?]]: Careful: a descriptive answer only.
- [[Q47 Does wind mean birds leave|Wind lowered richness by 17%. Do birds leave when it's windy?]]: Detection, not habitat.

## Diagnostics and limitations
- [[Q29 Your data are underdispersed|Your data are underdispersed. Is a Poisson model still OK?]]: Why underdispersion makes the results conservative.
- [[Q30 Why not negative binomial|Why not use a negative binomial model?]]: It fixes the opposite problem.
- [[Q31 Is there spatial autocorrelation|Is there spatial autocorrelation, and does it matter?]]: Moran's I on the residuals.
- [[Q32 Why not occupancy models|Your richness ignores imperfect detection. Why not occupancy models?]]: The gold standard, and why it is the next step.
- [[Q33 What does the DHARMa hump mean|What do the DHARMa residual plots show?]]: Simulated residuals, the hump and what it implies.
- [[Q34 Can you say anything about properties|Property is confounded with year and dates. What can you say about properties?]]: The limit no statistics can fix.
- [[Q35 What about observers|Why didn't you model observer effects?]]: Partly confounded with property.
- [[Q36 Other limitations|What are the other limitations?]]: The full honest list in one place.

## Meaning and next steps
- [[Q40 What would you do next|What would you do next with more time?]]: The advanced methods the Discussion names.
- [[Q41 What should managers do|What does this mean for management?]]: Total richness is the wrong target.
- [[Q42 Isn't removing trees bad for biodiversity|If removing trees lowers species richness, isn't that bad for biodiversity?]]: Biodiversity is not a headcount.
- [[Q43 How would you redesign the study|How would you redesign the study?]]: Break the confounding by design.
- [[Q44 How did the project change|How did your project change since the Project Report?]]: Proposal, Report, Final Draft.
- [[Q45 Is the code reproducible|Is your analysis reproducible?]]: The R project structure.

## Your examiner
- [[Q48 What would Dr Roberts ask|Questions Dr. Roberts is most likely to ask]]: Based on his written feedback on the Report and the Final Draft.

## Related maps
[[MOC - Molecular Insights]] · [[MOC - Figures and Results]] · [[MOC - The Project]] · [[Start Here]] · [[Learning Path]]
