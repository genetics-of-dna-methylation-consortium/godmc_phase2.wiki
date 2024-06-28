# MODULE STATUS

**Developer contact:** [Dr Eilis Hannon](E.J.Hannon@exeter.ac.uk), [Siyi Wang](s.w.wang@exeter.ac.uk)

**Scripts status:** Ready

**Prerequisite scripts:** `./00-setup_folders.sh`, `./01-check_data.sh`, `./02-snp_data.sh`, `./03a-methylation_variables.sh`

**Data upload method:** Manual upload to GoogleDrive

# GWAS on age acceleration
Performing a genome-wide association study involves analyzing biological age biomarkers measured by three epigenetic clocks: Horvath’s clock, Levine’s clock, and DunedinPACE clock. Please make sure you've run the `./01-check_data.sh`, `./02-snp_data.sh` and `./03a-methylation_variables.sh` before you run the following script.

To initiate the analyses, execute the following script:

```
./10a-gwas_aar.sh
```

In cases where age serves as a variable phenotype, there will be a total of six estimated age accelerations (two for each clock). These will be treated as phenotypes in the GWAS. GCTA will be utilized for fastGWA computations.

The script will systematically process each phenotype, performing the following steps:

1. Compute a sparse genetic relationship matrix (GRM) for autosome.
2. Execute fastGWA.
3. Generate Manhattan plots, QQ plots based on the GWAS result.


Please check the following graphs:

1. `results/10/*SD_manhattan.pdf` - This graph displays SNPs with a P-value greater than 0.01 on a genomic scale. The y-axis represents the -log10 of the P-value, while the x-axis indicates the position on the chromosome.
2. `results/10/*SD_qqplot.png` - This plot showcases observed P-values for each SNP, sorted from largest to smallest and plotted against expected values from a theoretical χ2-distribution.


# Hertabitlity on age acceleration
Since the SNP heritability measures the proportion of phenotypic variance explained by all measured SNPs, accurate estimation of SNP heritability can help us better understand the degree to which measured genetic variants influence phenotypes.

To initiate the analyses, execute the following script:
```
./10b-heritability_aar.sh
```
For each phenotype, the result will be saved in the .hsq file under the `results/10` folder.
More details about .hsq file can be found in [GCTA](https://yanglab.westlake.edu.cn/software/gcta/#GREMLanalysis).

In the .hsp file, there are 10 parameters:
1. V(G) is the genetic variance;
2. V(e) is the environmental variance;
3. Vp is the phenotypic variation;
4. V(G)/Vp is the heritability;
5. logL is the log likelihood for the full model;
6. logL0 is the log likelihood for the residual model;
7. LRT is 2[logL - logL0] which is distributed as a mixture of 0;
8. df is the degreed of freedom for chi-squared;
9. Pval is the p value;
10. n is the sample size;