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
- [[Q02 Why does this matter|Why does this question matter?]]: Why grassland birds and trees are worth studying.
- [[Q03 What were your hypotheses|What were your hypotheses?]]: H1 property versus H2 habitat, plus the window-size question.
- [[Q04 What is the main finding|What is your main finding?]]: Habitat beats property, and trees push the two bird groups in opposite directions.

## Data and design
- [[Q05 Where do the data come from|Where do your data come from?]]: The USGS data release behind the project.
- [[Q06 Why one row per point|Why did you combine the three visits into one row per point?]]: Why the point, not the visit, is the unit, and what changed after the Project Report.
- [[Q07 Why exclude fly-overs|Why did you exclude birds that only flew over?]]: The rule for when a species counts.
- [[Q08 Why drop 40 points|Why did you drop 40 points, and does it bias the results?]]: Missing habitat values and the same-data rule.
- [[Q09 What is spatial covariance|What is spatial covariance, in plain words?]]: The satellite measure of whether trees and grass are separated.
- [[Q10 Why both spatial covariance and tree cover|Why use both spatial covariance and tree cover?]]: How much tree versus how it is arranged.
- [[Q11 Why three window sizes|Why did you test three window sizes?]]: The distance question: 90 m, 270 m and 810 m squares.
- [[Q12 Why two responses|Why two responses, all species and focal species?]]: The total versus the species that are in trouble.

## The model
- [[Q13 Why Poisson|Why a Poisson model and not ordinary regression?]]: Counts need a count model.
- [[Q14 Why switch to a property random intercept|Why did you switch from a point random intercept to (1]]
- [[Q15 Why random not fixed|Why is property a random effect and not a fixed effect?]]: What a random intercept gives you.
- [[Q16 Are five levels enough|Aren't five properties too few for a random effect?]]: The honest answer about estimating spread from five groups.
- [[Q17 How do you read a rate ratio|How do you read a rate ratio?]]: Turning model output into a percentage.
- [[Q18 Why standardize|Why did you standardize the habitat measures? What does "per SD" mean?]]: z-scores and why they make effects comparable.
- [[Q19 Why wind and sky|Why include wind and sky, and why their averages?]]: Weather changes what observers detect.
- [[Q37 What is a GLMM|What exactly is a GLMM, and what is your model?]]: The model in words, symbols and R.
- [[Q38 Did all models converge|Did your models fit cleanly? Any singular fits?]]: Convergence, and the old singular fits.
- [[Q39 What does a confidence interval mean|What does your 95% confidence interval mean?]]: Reading an uncertainty range honestly.

## Model selection
- [[Q20 Why AICc|What is AICc, why AICc instead of AIC, and did it change anything?]]: The model score and its small-sample correction.
- [[Q21 Why not p-values or stepwise|Why compare models instead of using p-values or stepwise selection?]]: Writing models down in advance and comparing them once.
- [[Q22 Why is the focal best model unclear|Why is the best focal model unclear?]]: Two models share the support, but the tree effect is clear.
- [[Q23 What does a weight of 0.97 mean|What does an Akaike weight of 0.97 mean?]]: A model's share of the support among the eight.
- [[Q24 Why not all three scales in one model|Why not put all three window sizes in one model?]]: Overlapping measures compete for the same information.
- [[Q25 Why does M2a do worse than the null|How can adding a predictor make a model worse than the property-only model?]]: The AICc penalty doing its job.

## Results
- [[Q26 What does 52 percent mean|What does "habitat explained 52% of the property variance" mean?]]: Reading the drop in how much properties differ.
- [[Q27 Why do the two responses react oppositely to trees|Why do all species and focal species respond oppositely to trees?]]: Edges add common birds; trees push out the specialists.
- [[Q28 Why does the best scale differ|Why is the best window 810 m for all species but 90 m for focal species?]]: Wide landscape versus small open patches.
- [[Q46 Which property is best for grassland birds|Which property is best for grassland birds?]]: Careful: describe, don't rank.
- [[Q47 Does wind mean birds leave|Wind lowered richness by 17%. Do birds leave when it's windy?]]: Fewer birds detected, not fewer birds there.

## Diagnostics and limitations
- [[Q29 Your data are underdispersed|Your data are underdispersed. Is a Poisson model still OK?]]: Why tighter-than-expected data make the results cautious, not wrong.
- [[Q30 Why not negative binomial|Why not use a negative binomial model?]]: It fixes the opposite problem.
- [[Q31 Is there spatial autocorrelation|Is there spatial autocorrelation, and does it matter?]]: Are nearby points more alike than the model expects?
- [[Q32 Why not occupancy models|Your richness ignores missed birds. Why not occupancy models?]]: The gold standard, and your next step.
- [[Q33 What does the DHARMa hump mean|What do the DHARMa plots show?]]: The simulation check, the bunching and the hump.
- [[Q34 Can you say anything about properties|Property is tangled with year and dates. What can you say about properties?]]: The limit no statistics can fix.
- [[Q35 What about observers|Why didn't you include observers in the model?]]: Observers overlap with property.
- [[Q36 Other limitations|What are the other limitations?]]: The full honest list in one place.

## Meaning and next steps
- [[Q40 What would you do next|What would you do next with more time?]]: The next-step methods, each aimed at a known weakness.
- [[Q41 What should managers do|What does this mean for management?]]: Aiming for the most species is the wrong goal.
- [[Q42 Isn't removing trees bad for biodiversity|If removing trees lowers the number of species, isn't that bad for biodiversity?]]: Biodiversity is not just a headcount.
- [[Q43 How would you redesign the study|How would you redesign the study?]]: Untangle property and year by design.
- [[Q44 How did the project change|How did your project change since the Project Report?]]: Proposal, Report, Final Draft.
- [[Q45 Is the code reproducible|Is your analysis reproducible?]]: How the R project is set up.

## Your examiner
- [[Q48 What would Dr Roberts ask|Questions Dr. Roberts is most likely to ask]]: Based on his written feedback on the Report and the Final Draft.

## Related maps
[[MOC - Molecular Insights]] · [[MOC - Figures and Results]] · [[MOC - The Project]] · [[Start Here]] · [[Learning Path]]
