# Input

Hydra requires as input:

- A genotype, it can be either a plink .bed file or a previously hydra's own sparse index file. Also required are the corresponding .fam (individuals id) an .bim files (snp ids). 
- For BayesRR-RC, a phenotype, a text file with the family ID (FID) in the first, within-family ID (IID) in the second column and the phenotype of interest in the third column, this phenotype will be centered to mean 0 and scaled to variance 1 by hydra, _all further results interpretation should take this into account_. The phenotype file does not have a header.
- For BayesW, the first two columns are the same as for BayesRR. The third column contains the logarithm of the phenotype, which is not centered nor scaled.
- For BayesW, additional covariates (for example PCs, sex) can be included in the model in the .cov file. The .cov file expects the first two columns just as in the phenotype file and the remaining columns represent the model matrix of the covariates, separated by space. The .cov file does not have a header.
- Models parameters, see BayesRR and BayesW for further details.

# Setting genotype files

