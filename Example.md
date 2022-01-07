This tutorial describes how to use `hydra` to run BayesRR-RC and BayesW. To install `hydra` please follow the instructions in : [Requirements and installation](https://github.com/medical-genomics-group/hydra/wiki/Requirements-and-Installation).

Here, we will outline how to :

1. generate sparse data
2. run BayesRR-RC or BayesW
3. convert the output binary files to long format
4. summarise the posterior estimates to get the SNP heritability

Make sure you are in the `hydra` folder to run the command lines.


**Dataset**

You will find a simulated `.bed/.bim/.fam` fileset with 10000 markers and 5000 individuals in `hydra/example`. 

**Phenotypes**

We simulated two different phenotypes in `normal.phen` and `Weibull.phen` drawing effect sizes from (a) a Normal distribution and (b) a Weibull distribution so that we could run BayesRR-RC and BayesW, respectively. For (a) we partitioned the genetic variance across two groups indexed in `normal.annot` with specific group variances: `a1 = 0.4` and `a2 = 0.1` written in `normal.h2`. We randomly selected 200 markers (100 in each group) as causal variants that can be found in `normal.beta`. 

To run BayesW (b) there is an additional file `Weibull.fail` indicating whether a person was a failure (1) or censored (0). In this example the data does not have group-specific variances, however, it is possible to run BayesW also with groups, similarly as is demonstrated for BayesRR-RC. The hyperparameters used for simulating the data are written in `Weibull.h2`. We randomly selected 200 markers as causal variants that can be found in `Weibull.beta`. 

###
**1. Generating sparse data**

If you are dealing with large datasets, we build a sparse index file that can be used with the sparse index or mixed representation options to decrease the RAM memory footprint. The mixed representation is currently only implemented for BayesRR-RC. 

You can preprocess the `.bed/.bim/.fam` fileset with the command : 

```
src/hydra \
  --bed-to-sparse \
  --bfile example/t_M10K_N_5K \
  --pheno example/normal.phen \
  --blocks-per-rank 4 \
  --sparse-dir example \
  --sparse-basename t_M10K_N_5K
```

This will generate sparse output files as `example/t_M10K_N_5K.{ss1, sl1, si1, ss2, sl2, si2}`. Options are described in [Preprocessing](https://github.com/medical-genomics-group/hydra/wiki/Preprocessing).

###

**2. Running the models**

To run **BayesRR-RC** with annotations `a1` and `a2`, you will need two files located in `example`: 

1. `normal.group` where each line represents a SNP and contains an integer from 0 to 1 indicating to which group each SNP belongs. It is very important that the SNP order matches the SNP order in the `.bim` file. 

2. `normal.mS` where you will find a matrix of slab variances with `0.0001,0.001,0.01,0.1` repeated 2 times. Here, each group has it's own set of mixtures separated by a semi-colon with mixture `1 = 0.001`, `2 = 0.01`, `3 = 0.1`.

In case if there is a need to create your own annotations, it is recommended to add MAF-LD groups as described in the paper. 

Then you can create a directory for the output and use the command: 

```
mkdir example/out_bayesRR_RC

src/hydra \
  --number-individuals 5000 \
  --number-markers 10000 \
  --mpibayes bayesMPI \
  --pheno example/normal.phen \
  --chain-length 500 \
  --thin 5 \
  --mcmc-out-dir example/out_bayesRR_RC \
  --mcmc-out-name t_M10K_N_5K \
  --shuf-mark 1 \
  --sync-rate 1 \
  --sparse-dir example \
  --sparse-basename t_M10K_N_5K \
  --sparse-sync \
  --groupIndexFile example/normal.group \
  --groupMixtureFile example/normal.mS \
```

You will then find a `.csv` file with the model's hyper-parameters, a `.bet` binary file that stores the effect sizes, and a `.cpn` binary file which stores SNP allocation to mixtures in `example/out`. 
 
###

The example for running **BayesW** is without groups but in general, groups can be included via `.group` and `.mS` files as demonstrated in the previous example. If no group-specific files are given, we can pass the mixture constants via option `--S`, for example `--S 0.001,0.01,0.1`. It is also necessary to specify the number of quadrature points, for example `--quad_points 25`.

The program with the sparse files (created as described above) can be executed in the following way:

```
mkdir example/out_bayesW

src/hydra \
  --number-individuals 5000 \
  --number-markers 10000 \
  --mpibayes bayesWMPI \
  --pheno example/Weibull.phen \
  --failure example/Weibull.fail \
  --quad_points 25 \
  --chain-length 500 \
  --thin 5 \
  --mcmc-out-dir example/out_bayesW \
  --mcmc-out-name t_M10K_N_5K \
  --shuf-mark 1 \
  --sync-rate 1 \
  --sparse-dir example \
  --sparse-basename t_M10K_N_5K \
  --sparse-sync \
  --S 0.001,0.01,0.1
```

###

You can also read data directly from the `.bed/.bim/.fam` fileset when running BayesRR-RC and BayesW. To do so, you need to use option `--bfile` as follows:

```
mkdir example/out_bayesW

src/hydra \
  --number-individuals 5000 \
  --number-markers 10000 \
  --mpibayes bayesWMPI \
  --pheno example/Weibull.phen \
  --failure example/Weibull.fail \
  --quad_points 25 \
  --chain-length 500 \
  --thin 5 \
  --mcmc-out-dir example/out_bayesW \
  --mcmc-out-name t_M10K_N_5K \
  --shuf-mark 1 \
  --sync-rate 1 \
  --bfile example/t_M10K_N_5K \
  --S 0.001,0.01,0.1
```

Finally, you can also specify the `.bed/.bim/.fam` and `sparse` filesets with option `--threshold-fnz` to use the mixed representation for BayesRR-RC only. See [BayesRR-RC](https://github.com/medical-genomics-group/hydra/wiki/BayesRR-RC) and [BayesW](https://github.com/medical-genomics-group/hydra/wiki/BayesW-RC) for details and further options. We advice that you also read our [Home](https://github.com/medical-genomics-group/hydra/wiki) page.

###

**3. Convert binary files to long format**

We will now extract the beta estimates from the `.bet` binary file for the BayesRR-RC run. To do so, we need to convert the binary file to long format as described in [Extract bet cpn](https://github.com/medical-genomics-group/hydra/wiki/Extract-bet-cpn).

First, you need to compile extraction script in `postproc`: 

```
cd postproc
make
```

Second, you can run `extractBeta.sh` as follows : 

```
mkdir ../example/long_format_bayesRR_RC
./extractBeta.sh ../example long_format_bayesRR_RC t_M10K_N_5K 5 ../example/out_bayesRR_RC
```

If you wish to use the `.cpn` binary file which stores SNP allocation to mixtures you can run the same command with `extractCpn.sh`. 

###
**4. Summarising the posterior distribution**

You can now summarise the BayesRR-RC posterior distribution using R. We created a script `example/plot_example.R` to summarise and plot the genetic variance explained by `a1` and `a2` and by mixtures `1 = 0.001`, `2 = 0.01` and `3 = 0.1`. 

See [plot_example.pdf](https://github.com/medical-genomics-group/hydra/blob/master/example/plot_example.pdf). _To reproduce this plot you can add the following seed when running BayesRR-RC : `--seed 47756503`._
