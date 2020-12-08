This tutorial describes how to use `hydra` to run BayesRR-RC and BayesW. To install `hydra` please follow the instructions in : [Requirements and installation](https://github.com/medical-genomics-group/hydra/wiki/Requirements-and-Installation).

Here, we will outline how to :

1. generate sparse data
2. run BayesRR-RC or BayesW
3. convert the output binary files to long format
4. summarise the posterior estimates to get the SNP heritability


**Dataset**

You will find a simulated `.bed/.bim/.fam` fileset with 2,000 markers and 200 individuals in `hydra/example`. 

**Phenotypes**

We simulated two different phenotypes in `normal.phen` and `weibull.phen` drawing effect sizes from (1) a normal distribution and (2) a Weibull distribution. For (1) we partitioned the genetic variance across two groups with specific group variances : `a1 = 0.2` and `a2 = 0.3`. For (2) ... In both cases, we randomly selected 20 markers as causal variants that can be found in `normal.beta` and `weibull.beta`. The genetic values simulated are in `normal.h2` and `weibull.h2`.


**1. Generating sparse data**

If you are dealing with large datasets, we build a sparse index file that can be used with the sparse index or mixed representation options to decrease the RAM memory footprint. Let's preprocess our dummy test dataset ! 

You can preprocess the `.bed/.bim/.fam` fileset with the command : 

`src/hydra`\
` --bed-to-sparse`\
` --bfile example/dummy_test_M2000_N200`\
` --pheno example/normal.phen`\
` --blocks-per-rank 4`\
` --sparse-dir example`\
` --sparse-basename dummy_test_M2000_N200`

This will generate sparse output files as `example/dummy_test_M2000_N200.{ss1, sl1, si1, ss2, sl2, si2}`. Options are described in [Preprocessing](https://github.com/medical-genomics-group/hydra/wiki/Preprocessing).


** 2. Running the models**


If you wish to run **BayesRR-RC** ...


If you wish to run **BayesW** ...



**3. Getting the long format files**

**4. Summarising the posterior distribution**
