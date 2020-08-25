# BayesW

BayesW is a Weibull survival Bayesian regression model with spike and slab and mixture allocating prior over the effect sizes, effects can grouped by introducing its own set of hyperparameters for each group.

You can invoke BayesW by calling hydra with the following flag

`--mpibayes bayesWMPI`

BayesW uses the same options as [BayesRR-RC](https://github.com/medical-genomics-group/hydra/wiki/BayesRR-RC).

## Mandatory options to run BayesW

`--failure <filename.fail>` specifies the failure file containing the individual level information about the failure indicators

`--quad_points <number of quadrature points>` specifies the number of quadrature points used for Adaptive Gauss-Hermite quadrature. Currently possible options are 3, 5 ,7, 9, 13, 15, 17, 25 quadrature points. More points yields greater precision but the computations might take more time. 

## Additional options to run BayesW

`--covariates <filename.cov>` specifies the file containing model matrix of the additional covariates (PCs, sex) with FID and IID in the first column. No header, space separated.
