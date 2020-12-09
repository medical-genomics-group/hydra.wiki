This tutorial describes how to use `hydra` to run BayesRR-RC and BayesW. To install `hydra` please follow the instructions in : [Requirements and installation](https://github.com/medical-genomics-group/hydra/wiki/Requirements-and-Installation).

Here, we will outline how to :

1. generate sparse data
2. run BayesRR-RC or BayesW
3. convert the output binary files to long format
4. summarise the posterior estimates to get the SNP heritability


**Dataset**

You will find a simulated `.bed/.bim/.fam` fileset with 2,000 markers and 200 individuals in `hydra/example`. 

**Phenotypes**

We simulated two different phenotypes in `normal.phen` and `weibull.phen` drawing effect sizes from (1) a Normal distribution and (2) a Weibull distribution. For (1) we partitioned the genetic variance across two groups with specific group variances : `a1 = 0.2` and `a2 = 0.3` indexed in `normal.annot`. For (2) ... In both cases, we randomly selected 20 markers as causal variants that can be found in `normal.beta` and `weibull.beta`. The genetic values simulated are in `normal.h2` and `weibull.h2`.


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


**2. Running the models**

To run **BayesRR-RC** you will need to add MAF and LD groups to each of your annotation. In this example, we created 4 MAF-LD groups per annotation with two groups based on median of MAF each split into two groups based on median LD score, giving a total of 8 MAF-LD-annotation groups. You can compute the LD scores using [gcta](https://cnsgenomics.com/software/gcta/#ComputingLDscores) to create your own MAF-LD groups.

In `normal.group` each line represents a SNP and contains an integer from 0 to 11 indicating to which group each SNP belongs. It is very important that the SNP order matches the SNP order in the `.bim` file. 

In `normal.mS` you will find a matrix of slab variances with `0.0001,0.001,0.01,0.1` repeated 8 times. Here, each group has it's own set of mixtures separated by a semi-colon with mixture `1 = 0.0001`, `2 = 0.001`, `3 = 0.01`, `4 = 0.1`.

Once you have these two files ready, you can run BayesRR-RC with the command : 

`src/hydra`\
`--number-individuals 200`\
`--number-markers 2000`\
`--mpibayes bayesMPI`\
`--pheno example/normal.phen`\
`--chain-length 5001`\
`--thin 5`\
`--mcmc-out-dir example/out`\
`--mcmc-out-name dummy_test_bayesRR_RC`\
`--shuf-mark 1`\
`--sync-rate 1`\
`--sparse-dir example`\
`--sparse-basename dummy_test_M2000_N200`\
`--sparse-sync`\
`--groupIndexFile example/normal.group`\
`--groupMixtureFile example/normal.mS`

You should now have : a `.csv` file with the model's hyper-parameters, a `.bet` binary file which stores the effect sizes and a `.cpn` binary file which stores SNP allocation to mixtures in `example/out`. See[BayesRR-RC](https://github.com/medical-genomics-group/hydra/wiki/BayesRR-RC) for details and further options. You can also read the **Outputs** section in [Home](https://github.com/medical-genomics-group/hydra/wiki).


If you wish to run **BayesW** ...



**3. Getting the long format files**

**4. Summarising the posterior distribution**
