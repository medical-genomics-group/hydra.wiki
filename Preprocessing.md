## Preprocessing to sparse format

To decrease the RAM memory footprint, we build a sparse index file that can be used with the sparse index or mixed representation options and split the data to multiples compute nodes.

You can invoke preprocessing by calling hydra with the following flag :

`--bed-to-sparse`


## Options
`--bfile` Input data as .bed file, you need to specify the file name without the .bed extension.

`--pheno` Input phenotype file.

`--blocks-per-rank`

`--sparse-dir` Directory of sparse files for output.

`--sparse-basename` Name of output sparse files.


## Example

`~/hydra/build/src/hydra --bed-to-sparse --bfile ukb_chr2_N_QC --pheno data.phen --blocks-per-rank 4 --sparse-dir . --sparse-dirukb_chr2_N_QC`