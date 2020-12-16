Welcome to the `hydra` wiki! 

`hydra` is a high performance, parallel software for Bayesian inference of spike and slab models for linear regression and survival analysis in GWAS. It is written in C++ using extensive optimisations and code vectorisation. It relies on plink's .bed format and it allows to load all data into memory using either: 

1. the original .bed representation (medium memory requirements and fast computation)
2. a sparse index representation (big memory requirements and very fast computation)
3. a mixed representation (optimal memory requirements and fast computation)


## Getting started

`hydra` is designed for high performance computing (HPC) and is best supported by intel compilers on AVX >=2 architectures, in a single node, or on a distributed environment through MPI. See [Requirements and installation](https://github.com/medical-genomics-group/hydra/wiki/Requirements-and-Installation) for further details.

## Documentation

Hydra has two main modes:

- BayesRR-RC for grouped spike and slab Bayesian linear regression with finite mixture slabs. This model outperforms traditional GWAS in its power to detect small effect sizes (potential causal variants) while adjusting for potential biases from strong LD between SNPs, additionally it allows to convey prior biological information into our model in the form of group annotations. A BayesRR-RC model with only one group and 4 mixtures is equivalent to the BayesR model. See [BayesRR-RC](https://github.com/medical-genomics-group/hydra/wiki/BayesRR-RC) for usage and further details.

- BayesW for grouped spike and slab Bayesian inference on survival analysis with Weibull likelihoods. The model allows using data from right-censored phenotypes making it possible to analyse traits such as time-to-diagnosis or time-to-event. See [BayesW](https://github.com/medical-genomics-group/hydra/wiki/BayesW) for further details. 

Before using any of the above models, it may be necessary to build a sparse index file if working with the sparse index or mixed representation. We also allow splitting this sparse file in order to distribute it in many computing nodes. See [Preprocessing](https://github.com/medical-genomics-group/hydra/wiki/Preprocessing) for further details.

## Outputs

`hydra` main output consists of a csv file with the model's hyper-parameters (variance explained by group, residuals variance, heritability and markers in the model per sample). Each column of the file represents a hyperparameter and each row a posterior sample. See [Hyperparameter-file](https://github.com/medical-genomics-group/hydra/wiki/Hyperparameter-file) for further info. 

The two other main outputs are (1) a binary file with extension .bet, which stores the effect sizes per SNP per sample, this file needs post-processing in order to be amenable to downstream analyses and (2) a binary file with extension .cpn which stores the allocation to mixture per snp per sample, this file also needs post-processing in order to be amenable to downstream analyses, see [Extract-bet-cpn](https://github.com/medical-genomics-group/hydra/wiki/Extract-bet-cpn) for further information. 


## Citing

If you find `hydra` useful for your research, please cite us :

https://doi.org/10.1101/2020.09.04.20188433


