# Input

Hydra requires as input:

- A genotype, it can be either a plink .bed file or a previously hydra's own sparse index file. Also required are the corresponding .fam (individuals id) an .bim files (snp ids). 
- For BayesRR, a phenotype, a text file with the individuals id in the first column and the phenotype of interest in the second column, this phenotype will be centered to mean 0 and scaled to variance 1 by hydra, _all further results interpretation have to take this into account_.
- Models parameters, see BayesRR and BayesW for further details 

# Setting genotype files

