# MODULE STATUS

**Developers:** Dr Jenny van Dongen, j.van.dongen@vu.nl

**Scripts status:** Ready. Please upload your results before **October 31, 2026**

**Prerequisite scripts:** `00-setup_folders.sh`, `01-check_data.sh`, `02-snp_data.sh`, `10a-gwas_aar.sh`

**Inclusion:** **ALL COHORTS** (minimum sample size 100). 450k, EPICv1, and EPICv2. 

Also for cohorts that do NOT include twins.

**Data upload method:** Manual upload to GoogleDrive. Please contact [j.van.dongen@vu.nl](mailto:j.van.dongen@vu.nl) to receive access.

# Run GWAS of a DNA methylation signature of monozygotic twinning
A Genome-Wide Association Study (GWAS) will be conducted using a DNA methylation-derived phenotype for monozygotic (MZ) twinning (https://www.nature.com/articles/s41467-021-25583-7). We hypothesize that this DNA methylation score might also be elevated in individuals with a vanished MZ twin or a propensity to MZ twinning, and aid in the detection of genetic variants associated with MZ twinning. Analyses will be adjusted for the first 10 Principal Components (PCs) derived from the genotype data, age, sex, and cohort-supplied batch covariates. Please make sure you've run the `01-check_data.sh` and `02-snp_data.sh` before you run the following scripts. Module 13 will take 5-10 minutes to run for a cohort with a sample size < 3000.

**INCLUSION CRITERIA** EPIC (v1 or v2) or 450K data.

**EXCLUSION CRITERIA** Sample size < 100.

# Additional R-packages required: glmnet and ROCR  
To install the package, run:
```
install.package(“glmnet”)
install.packages("ROCR")
```
# Optional phenotype file for MZ Twinning
Only cohorts that include twins should provide a phenotype file, containing IID and Twinzygosity. The column Twinzygosity should contain values of “MZ” or “DZ” or "UZ" for all twins (including single twins from incomplete pairs). MZ means monozygotic. DZ means dizygotic. UZ means unknown zygosity. Any other individuals in the dataset from twin cohorts (for example, parents, siblings, unrelated individuals) should have “non-twin” in this column.
An example of the phenotype file that twin cohorts should put in their `input_data` directory is provided below.
```
IID Twinzygosity
1 DZ
2 DZ
3 MZ
4 MZ
5 non-twin
```

For twin cohorts, please specify the name (including directory) of your phenotype file in the config file:


```
phenotypes_MZT="${home_directory}/input_data/Pheno_EPIMZT.txt"

```
All cohorts without twins should not provide a phenotype file, and should not change the default setting of the config file:

``` 
phenotypes_MZT="NULL"

```

To run the GWAS, run the following script:
```
./13a-gwas_MZepi.sh
```

The script will:

1. Generate MZ-EpiScores (epigenetic signature of MZ twins) 
2. Classify samples as “predicted MZ twin” or “predicted non-twin” and generate descriptives of the MZ twinning epigenetic score (pdf file with boxplots and .RData file with frequencies of the number of samples predicted as MZ twin and non-twin).
3. Perform fastGWA 
4. Generate Manhattan plots and QQ plots based on the GWAS results.

Please check the following graphs:
1.  `MZEpiscore_distribution.pdf`- This graph displays the continuous MZ-EpiScores against known zygosity of twins (for twin cohorts). Two examples are provided below. For cohorts without twins, a boxplot showing the distribution in non-twins will be generated.
 <img width="504" alt="MZEpiscore_distribution" src="https://github.com/user-attachments/assets/177ad0c6-7f09-44af-abec-3ea5867c6dbb" />

<img width="504" alt="MZEpiscore_distribution_EPIC-1_2" src="https://github.com/user-attachments/assets/389960dd-2f02-4be5-9129-4474b9ccf5d0" />

2. `results/13/ GWASepiMZ_*_manhattan.pdf` - This graph displays SNPs with a P-value less than 0.01. The y-axis(starts from 2) represents the -log10 of the P-value, while the x-axis indicates the position on the chromosome. Please make sure the Manhattan plot contains data points for each chromosome. Here is an example:
<img width="3600" alt="GWASepiMZ_manhattan" src="https://github.com/user-attachments/assets/90b83100-6d97-4b4d-8906-5c2adceeca85" />

 
3. `results/13/ GWASepiMZ_*_qqplot.png` - This plot shows observed P-values for each SNP, sorted from largest to smallest and plotted against expected values from a theoretical χ2-distribution.
 
![GWASepiMZ_qqplot](https://github.com/user-attachments/assets/7cc06fd4-64d5-4c67-b5e2-c696fd49d3c6)

# Check, compress and encrypt results files for upload

To check that everything ran successfully and compress the output files from 13, please run:

```
./13b-check_compress_data.sh 
```

You will be asked to supply the encryption password. If the module was completed successfully, 2 compressed files, namely `MZepiGWAS_module13_${study_name}.tgz.md5sum` and `MZepiGWAS_module13 _${study_name}.tgz.gpg` will be generated and are now ready for upload to the GoogleDrive. Please follow the steps below to finish the upload:

1. Please download them to your local machine first;
2. Please upload the ` MZepiGWAS_module13_${study_name}.tgz.md5sum` and `MZepiGWAS_module13_${study_name}.tgz.gpg` via this link `https://drive.google.com/drive/folders/1Bir6C8H6zh2Li6_6SCBz4LmqaTWvhrbH?usp=drive_link`;


Please note that this step replaces the need to use the `check_upload.sh` script. 

Thank you for your contribution! Please do not hesitate to contact [j.van.dongen@vu.nl](mailto:j.van.dongen@vu.nl) if you have any questions.
