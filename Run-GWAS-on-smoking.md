# MODULE STATUS

**Developer contact:** [Dr Eilis Hannon](E.J.Hannon@exeter.ac.uk), [Siyi Wang](s.w.wang@exeter.ac.uk)

**Scripts status:** Ready

**Prerequisite scripts:** `./00-setup_folders.sh`, `./01-check_data.sh`, `./02-snp_data.sh`, `./03a-methylation_variables.sh`

**Data upload method:** Manual upload to GoogleDrive

# Run GWAS on smoking
A Genome-Wide Association Study (GWAS) will also be conducted for smoking using a DNA methylation derived phenotype for smoking exposure.
The estimated smoking scores of cohort are the phenotype. If the cell count, sex and age are variable phenotype, the fastGWA will adjust smoking score by using the variable phenotype. Please make sure you've run the `./01-check_data.sh`, `./02-snp_data.sh` and `./03a-methylation_variables.sh` and `./10a-gwas_aar.sh` and `./10b-hertability_aar.sh` before you run the following scripts.

To begin the analyses, run the following script:
```
./11a-gwas_smoking.sh
```
The script will:

1. Confirm if cell count has been estimated.
2. Generate quantitative covariates.
3. Perform fastGWA on smoking score.
4. Generate Manhattan plots, QQ plots based on the GWAS result.

Please check the following graphs:

1. `results/11/gwas_smoking_manhattan.pdf` - This graph displays SNPs with a P-value greater than 0.01 on a genomic scale. The y-axis represents the -log10 of the P-value, while the x-axis indicates the position on the chromosome.
2. `results/11/gwas_smoking_qqplot.png` - This plot showcases observed P-values for each SNP, sorted from largest to smallest and plotted against expected values from a theoretical χ2-distribution.


# Hertiability on smoking
Since the SNP heritability measures the proportion of phenotypic variance explained by all measured SNPs, accurate estimation of SNP heritability can help us better understand the degree to which measured genetic variants influence phenotypes.

To initiate the analyses, execute the following script:
```
./11b-heritability_smoking.sh
```
For each phenotype, the result will be saved in the .hsq file under the `results/11` folder. More details about .hsq file can be found in [GCTA](https://yanglab.westlake.edu.cn/software/gcta/#GREMLanalysis).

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

# Check and Compress files

To check that everything ran successfully and compress all the output files from 10 and 11, please run:
```
./11c-check_compress_data.sh
```
This indicates that two compressed files, namely `AgeSmokGWAS_${study_name}.tgz.md5sum` and `AgeSmokGWAS_${study_name}.tgz.gpg`, have been successfully generated and are now ready for upload to the GoogleDrive. Please follow the steps below to finish the upload:
1. Please download them to your local machine firstly;
2. Please upload the `AgeSmokGWAS_${study_name}.tgz.md5sum` and `AgeSmokGWAS_${study_name}.tgz.gpg` via this link `https://drive.google.com/drive/folders/19T0aSzh7xX6rX17pe6HBNImMYjoZEGSW?usp=sharing`;
3. Please notify us by emailing [Dr Eilis Hannon](E.J.Hannon@exeter.ac.uk) and [Siyi Wang](s.w.wang@exeter.ac.uk) with the **encryption passphrase**

Thank you so much. We hope you've enjoyed running our pipeline.