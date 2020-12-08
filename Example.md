This tutorial describes how to use `hydra` to run BayesRR-RC and BayesW. We will outline how to :

1. generate sparse data
2. run BayesRR-RC or BayesW
3. convert the output binary files to long format
4. summarise the posterior estimates to get the SNP heritability

**Dataset**

You will find a simulated `.bed/.bim/.fam` fileset with 2,000 markers and 200 individuals in `hydra/example`. 

**Phenotypes**

We simulated two different phenotypes in `normal.phen` and `weibull.phen` drawing effect sizes from (1) a normal distribution and (2) a Weibull distribution. For (1) we partitioned the genetic variance across three groups with specific group variances : `a1 = 0.2`, `a2 = 0.3` and `a3 = 0`. For (2) ... In both cases, we randomly selected 20 markers as causal variants that can be found in `normal.beta` and `weibull.beta`. The genetic values simulated are in `normal.h2` and `weibull.h2`.


### Generate sparse data

