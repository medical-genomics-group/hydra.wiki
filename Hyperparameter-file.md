## .csv output files

For **BayesRR-RC**, the .csv file contains per sample : 

- iteration number
- number of groups
- variance explained (sigmaG) by group
- residuals variance (sigmaE)
- heritability (h2)
- number of markers included
- number of groups
- number of mixtures
- prior inclusion probability per mixture per group

For **BayesW**, the .csv file contains per sample : 

- iteration number
- mu
- variance explained (sigmaG)
- shape parameter (alpha)
- Weibull heritability (h2)
- number of markers included
- number of groups
- number of mixtures
- variance explained (sigmaG) by group
- prior inclusion probability per mixture per group

If there are covariates specified then BayesW also outputs a .gam file with the covariate effect size estimates. 