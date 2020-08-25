## Binary output .bet and .cpn files

The two main output files (with extensions .bet and .cpn) are in binary format. The .bet file contains the information about the sampled effect sizes and .cpn file contains the information about the mixture (or spike) that the marker has been allocated to.

We convert the binary files into long format with scripts that extract non-zero effect size estimates (betas) and corresponding mixture allocations for a single chain. Iteration and SNP indexing (relative to the ordering of the .bim file) both start from 0.

## Steps

- Scripts are located in https://github.com/medical-genomics-group/hydra/tree/master/postproc

- Compile extraction scripts in `Makefile` by `make`

- Wrapper scripts `extractBeta.sh` and `extractCpn.sh` takes five arguments: parsingFolder - folder where output will be saved, folder_name - folder name where the specific run will be stored, file_name - name of .bet/.cpn file for the run, THIN - thinning of the original chain, path - path to the files containing the runs.

- Final long format is "iteration | SNP index | beta/mixture" and the output only contains non-zero effect size estimates and their corresponding mixture allocations.
