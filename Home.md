Some how-to's for code review and assertions (useful when assessing whether code and analyses are likely to be correct): 

## Mechanical: rebuild a "toy" package to see if vignettes work properly
* a positive control (no conflicts, merge should succeed without resolution, vignettes build)
* a negative control (conflicts must be resolved before pull request can be merged, vignettes build)
* another negative control (no conflicts, but the merge will break the build)

## Logical: check within an analysis if something which "should" be true actually is
* an assertion of mutual exclusivity in the data which should succeed
* an assertion of mutual exclusivity in the data which should fail 

## Statistical: power and sample size for various tasks and tests 
* power to detect differences in proportions given K violations in N samples (e.g. IDH/TET2) using various tests
* power to detect differences in proportions given N samples and a prior distribution from a pilot experiment (e.g. scRNA)
* power to detect a population at an expected probability of _p_ where _p_ is quite small and N will need to be very large (neurogenesis)

## Plotting and execution: communicating results 
* fit a mixture model as outlined in [my project 2 chunk](https://github.com/ttriche/ExpDesign2021/blob/main/vignettes/project2_chunks/project2_tim.md#sort-of-bonus-resampling), use this to "gate" cells, plot results in terms of discriminating populations by species
* same thing but discriminate by cell type (relatively common, see also [scGate](https://www.biorxiv.org/content/10.1101/2021.11.08.467740v1.full)
* not entirely dissimilar but take advantage of additional dimensions](https://ttriche.github.io/splenicDCmultiUMAP/) -- consider a balance between "not enough data reduction" and "too much data reduction" in terms of statistical power 

More to come but needed to commit this page 
