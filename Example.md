This tutorial describes how to use `hydra` to run BayesRR-RC and BayesW. To install `hydra` please follow the instructions in : [Requirements and installation](https://github.com/medical-genomics-group/hydra/wiki/Requirements-and-Installation).

Here, we will outline how to :

1. generate sparse data
2. run BayesRR-RC or BayesW
3. convert the output binary files to long format
4. summarise the posterior estimates to get the SNP heritability


**Dataset**

You will find a simulated `.bed/.bim/.fam` fileset with 2,010 markers and 200 individuals in `hydra/example`. 

**Phenotypes**

We simulated two different phenotypes in `normal.phen` and `weibull.phen` drawing effect sizes from (1) a Normal distribution and (2) a Weibull distribution. For (1) we partitioned the genetic variance across two groups with specific group variances : `a1 = 0.2` and `a2 = 0.3` indexed in `normal.annot`. For (2) ... In both cases, we randomly selected 20 markers as causal variants that can be found in `normal.beta` and `weibull.beta`. The genetic values simulated are in `normal.h2` and `weibull.h2`.


**1. Generating sparse data**

If you are dealing with large datasets, we build a sparse index file that can be used with the sparse index or mixed representation options to decrease the RAM memory footprint. Let's preprocess our dummy test dataset ! 

You can preprocess the `.bed/.bim/.fam` fileset with the command : 

```
src/hydra \
--bed-to-sparse \
--bfile example/dummy_test_M2000_N200_mac5 \
--pheno example/normal.phen \
--blocks-per-rank 4 \
--sparse-dir example \
--sparse-basename dummy_test_M2000_N200_mac5
```

This will generate sparse output files as `example/dummy_test_M2000_N200.{ss1, sl1, si1, ss2, sl2, si2}`. Options are described in [Preprocessing](https://github.com/medical-genomics-group/hydra/wiki/Preprocessing).


**2. Running the models**

To run **BayesRR-RC** with annotations `a1` and `a2`, you will need two file located in `example` : 

1. `normal.group` where each line represents a SNP and contains an integer from 0 to 1 indicating to which group each SNP belongs. It is very important that the SNP order matches the SNP order in the `.bim` file. 

2. `normal.mS` where you will find a matrix of slab variances with `0.0001,0.001,0.01,0.1` repeated 2 times. Here, each group has it's own set of mixtures separated by a semi-colon with mixture `1 = 0.0001`, `2 = 0.001`, `3 = 0.01`, `4 = 0.1`.

If you want to create your own annotations, we recommend adding MAF-LD groups as described in the paper. 

Then you can use the command : 

```
src/hydra \
--number-individuals 200 \
--number-markers 2010 \
--mpibayes bayesMPI \
--pheno example/normal.phen \
--chain-length 5001 \
--thin 5 \
--mcmc-out-dir example/out_bayesRR_RC \
--mcmc-out-name dummy_test_bayesRR_RC \
--shuf-mark 1 \
--sync-rate 1 \
--sparse-dir example \
--sparse-basename dummy_test_M2000_N200_mac5 \
--sparse-sync \
--groupIndexFile example/normal.group \
--groupMixtureFile example/normal.mS
```

You should now have : a `.csv` file with the model's hyper-parameters, a `.bet` binary file which stores the effect sizes and a `.cpn` binary file which stores SNP allocation to mixtures in `example/out`. 

See [BayesRR-RC](https://github.com/medical-genomics-group/hydra/wiki/BayesRR-RC) for details and further options. You can also read the **Outputs** section in [Home](https://github.com/medical-genomics-group/hydra/wiki).

###
If you wish to run **BayesW** ...


**3. Convert binary files to long format**

We will now extract the beta estimates from the `.bet` binary file. To do so, we need to convert the binary file to long format as described in [Extract bet cpn](https://github.com/medical-genomics-group/hydra/wiki/Extract-bet-cpn).

First, you need to compile extraction script in `postproc`: 

```
cd postproc
make
```

Second, you can run `extractBeta.sh` as follows : 

```
cd ..
./postproc/extractBeta.sh example long_formats dummy_test_bayesRR_RC 5 example/out_bayesRR_RC
```



**4. Summarising the posterior distribution**
