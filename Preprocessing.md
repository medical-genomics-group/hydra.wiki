## Preprocessing to sparse format

To decrease the RAM memory footprint, we build a sparse index file that can be used with the sparse index or mixed representation options and split the data to multiples compute nodes.

You can invoke preprocessing by calling hydra with the following flag :

`--bed-to-sparse`


## Options
`--bfile` Input data as .bed file, you need to specify the file name without the .bed extension.

`--pheno` Input phenotype file.

`--blocks-per-rank` Specifies how many blocks of markers each MPI process should use to preprocess the data.

`--sparse-dir` Directory of sparse files for output.

`--sparse-basename` Name of output sparse files.


## Example

`src/hydra \
 --bed-to-sparse \
 --bfile example/dummy_test_M2000_N200 \
 --pheno example/normal.phen \
 --blocks-per-rank 4 \
 --sparse-dir example \
 --sparse-dummy_test_M2000_N200`