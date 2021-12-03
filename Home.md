Some how-to's for code review and assertions (useful when assessing whether code and analyses are likely to be correct): 

## Mechanical: rebuild a "toy" package to see if vignettes work properly
Per Monday's discussion, let's assume we take an "all-or-nothing" approach to review. 
* ### a [positive control](PositiveMergeControl)
    (no conflicts, merge should succeed without resolution, vignettes build)
* ### a [negative control](NegativeMergeControl)
    (conflicts must be resolved before pull request can be merged, vignettes build)
* ### another [negative control](NegativeTestingControl)
    (no conflicts, but the merge will break the build)

## Logical: check whether assumptions or assertions hold
Let's consider just cherry-picking a commit (i.e., one discrete change in the code). 
* ### an assertion of mutual exclusivity in the data which should succeed
* ### an assertion of mutual exclusivity in the data which should fail 

## Statistical: power and sample size for various tasks and tests
Suppose we hypothesize that certain variants (say, H1, WT1, and NPM1; or IDH1, IDH2, TET2, and WT1) are (nearly) mutually exclusive in AML.
Or, alternatively, we might hypothesize that single-cell protocols have distinct differences in ability to resolve transcripts or cell types.
Last but not least, perhaps we have run an experiment where we failed to detect neurogenesis in adult human brain regions: what is our limit of detection, and what hypothesis (strictly formed, e.g. "there is less than 0.01% neurogenesis in adult human hippocampus) would we be powered to reject? 
* ### power to detect differences in proportions given K violations in N samples (e.g. IDH/TET2) using various tests
* ### power to detect differences in proportions given N samples and a prior distribution from a pilot experiment (e.g. scRNA)
* ### power to detect a population at an expected probability of _p_ where _p_ is quite small and N will need to be very large (neurogenesis)

## Plotting and execution: communicating results 
This is just the part where we draw pictures. Also known as the most important part of papers, grants, and presentations. 
* ### fit a mixture model as outlined in [my project 2 chunk](https://github.com/ttriche/ExpDesign2021/blob/main/vignettes/project2_chunks/project2_tim.md#sort-of-bonus-resampling), use this to "gate" cells, plot results in terms of discriminating populations by species
* ### same thing but discriminate by cell type (relatively common, see also [scGate](https://www.biorxiv.org/content/10.1101/2021.11.08.467740v1.full)
* ### not entirely dissimilar but take advantage of additional dimensions](https://ttriche.github.io/splenicDCmultiUMAP/) -- consider a balance between "not enough data reduction" and "too much data reduction" in terms of statistical power 

More to come but needed to commit this page 
