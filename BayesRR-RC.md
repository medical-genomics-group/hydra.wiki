# BayesRR-RC

BayesRR-RC is a Bayesian linear regression model with spike and slab prior over effect sizes, effects are grouped in groups, each group with its own set of hyper-parameters. 

You can invoke BayesRR by calling hydra with the following flag

`--mpibayes bayesMPI`

## Options

`--S <slab variances>` Slab mixture variances, the format should be of comma-separated positive real numbers. For example `--S 0.01,0.1` for a prior mixture of Gaussian distributions with 0 mean and variances 0.1 (big effects) and 0.01(small effects). This can be interpreted as the prior percentage of total variance explained that an effect has. This assumes only one group of effects exists.

`--mS <matrix of slab variances>` Matrix of mixture slab variances, the format should be of comma-separated positive real numbers for each group and a semi-colon to indicate the next set of mixtures belong to the next group. For example `--mS 0.01,0.1;0.1,1` indicates two groups, the first group with priors `0.01,0.1` and the second group `0.1,1`

`--groupIndexFile <group index file>` text file, where each line represents a SNP, and contains an integer from 0 to Number of groups - 1. This file tells the algorithm to which group each SNP belongs, our indexing starts at 0, this being the first group, the second group being group 1 and so forth.

`--groupMixtureFile <group mixture file>` In cases were there are many groups, its more practical to provide a file with the matrix of slab variances. This is a text file that follows the same convention as the `--mS` option: comma-separated positive real numbers for each group and a semi-colon to indicate the next set of mixtures belong to the next group. For example `--mS 0.01,0.1;0.1,1` indicates two groups, the first group with priors `0.01,0.1` and the second group `0.1,1`

`--groupPriorsFile <group priors file>` In case the default priors over the hyper-parameters need to be changed, the format should be of a text file with as many lines as there are groups,  

