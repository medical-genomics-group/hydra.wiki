This tutorial describes how to use `hydra` to run BayesRR-RC and BayesW. We will outline how to :

1. generate sparse data
2. run BayesRR-RC or BayesW
3. convert the output binary files to long format
4. summarise the posterior estimates to get the SNP heritability

### Data

You will find a simulated `.bed/.bim/.fam` fileset with 2,000 markers and 200 individuals in `hydra/example`. For this tutorial, we simulated two different phenotypes drawing effect sizes from (1) a normal distribution and (2) a Weibull distribution. In both cases, we randomly selected 20 markers as causal variants and the genetic variance is 0.5.



###