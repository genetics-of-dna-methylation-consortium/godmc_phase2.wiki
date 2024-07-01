# MODULE STATUS

**Developer:** ADHD: Maria Soler & Natalia Llonga

**Developer:** AD and Psoriasis: Josine Min

**Scripts status:** Ready

**Prerequisite scripts:** _script 00, 01, 02, 03a-03d_

**Data upload method:** Automatic upload to server

# PRS EWAS

A PRS EWAS will be performed on a range of complex traits, although **you do not need any phenotypic data**. If you have cord blood samples, you don't need to run this script. 

If your study has been part of any of the following GWAS meta-analyses, which has been used as the training data for the PRS calculations, it will not be included in the PRS analysis for that trait:

1. _Demontis, D., Walters, G.B., Athanasiadis, G. et al. Genome-wide analyses of ADHD identify 27 risk loci, refine the genetic architecture and implicate several cognitive domains. Nat Genet 55, 198–208 (2023). [https://doi.org/10.1038/s41588-022-01285-8](https://doi.org/10.1038/s41588-022-01285-8)_

2. _Budu-Aggrey A, Kilanowski A, Sobczyk MK et al. European and multi-ancestry genome-wide association meta-analysis of atopic dermatitis highlights importance of systemic immune regulation. Nature Comms, 14(1):6172 (2023) [https://doi.org/10.1038/s41467-023-41180-2](https://doi.org/10.1038/s41467-023-41180-2)_

3. _Dand N, Stuart PE, Bowes J et al. GWAS meta-analysis of psoriasis identifies new susceptibility alleles impacting disease mechanisms and therapeutic targets. medRxiv 2023.10.04.23296543; [https://doi.org/10.1101/2023.10.04.23296543](https://doi.org/10.1101%2F2023.10.04.23296543)_

Please run the following script to carry out the analyses:

```
./09-PRS_EWAS.sh
```

This script will loop through the different traits and for each trait it will:

- Generate the PRS using the weights provided in the parameters file.
- Standardise PRS to mean 0 and standard deviation of 1 and generate a histogram. When optional phenotype data are also provided additional plots will be generated to assess the relationship between the PRS and phenotypes provided.
- For ADHD, run EWAS on untransformed methylation values adjusted for age, sex, cell counts, predicted smoking and genetic PCs, and relatedness for those studies with related individuals. A sensitivity analysis including also non-genetic methylation PCs will be implemented.
- For AD and psoriasis, run EWAS on untransformed methylation values adjusted for age, sex, cell counts, predicted smoking and genetic PCs, and relatedness for those studies with related individuals. A sensitivity analysis including also non-genetic methylation PCs will be implemented.

We are going to followup this analysis with [reverse gear Mendelian randomization](https://pubmed.ncbi.nlm.nih.gov/30692117/).

Please note that the logfile may show the following error message:

```
Error in chol.default(K) :
  the leading minor of order 3 is not positive definite
```

These errors are nothing to worry about. The function will simply omit these from the output and continue generating other outputs.  We have decided to retain the error messages to indicate that statistics for some associations may be missing from the report as the model failed to converge for some of the CpGs. 
