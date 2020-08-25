## Binary output .bet and .cpn files

The two main output files (with extensions .bet and .cpn) are in binary format. The .bet file contains the information about the sampled effect sizes and .cpn file contains the information about the mixture (or spike) that the marker has been allocated to.

We convert the binary files into long format (iteration | SNP index | beta/mixture) with scripts that extract non-zero effect size estimates (betas) and corresponding mixture allocations for a single chain. Iteration and SNP indexing (relative to the ordering of the .bim file) both start from 0.

##Steps
-- Scripts are located in https://github.com/medical-genomics-group/hydra/tree/master/postproc


We first need to compile files -- `make `