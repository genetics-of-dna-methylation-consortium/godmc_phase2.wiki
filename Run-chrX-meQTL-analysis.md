# MODULE STATUS

**Developers:** Xiaopu Zhang and Haotian Tang

**Scripts status:** Ready. Please upload your results before Sep 30th, 2026

**Prerequisite scripts:** _scripts 00, 01, 02, 03_

**Data upload method:** Automated upload to the Bristol SFTP server

## Inclusion criteria

Cohorts with EPIC (v1 or v2) data only.

## Summary
Module 16 runs sex-stratified meQTL analyses of sex-chromosome variants against all methylation probes available after cohort-level quality control.

- Females: chrX methylation probes and autosomal methylation probes are tested against the available sex-chromosome variants.
- Males: chrX, chrY and autosomal methylation probes are tested against the available sex-chromosome variants.
- Genotypes and methylation phenotypes are split by sex before HASE processing.
- Available sex-chromosome variants are required for this module.
- Female-only, male-only and mixed-sex cohorts are supported.
- `16e` and `16f` are required positive-control validation steps.

### In this module:

- Sex-specific, all-probe methylation phenotype files are prepared in PLINK `.fam` sample order.
- Sex-chromosome variants are extracted separately for females and males and mapped to the HRC reference panel.
- HASE is used to generate shareable, sex-specific meta-analysis inputs without sharing raw individual-level genotype or methylation data. PAR regions are not recoded in the reference file, leading to loss of chr 25 in HASE steps.
- A HASE single-cohort analysis and an independent PLINK2 GWAS are run for the positive-control CpG `cg02883100`.
- HASE and PLINK effect estimates are aligned by allele and compared using beta and standard-error plots.
- The meta-analysis inputs and validation outputs are archived for upload to the central SFTP site in Bristol.

### Inclusion criteria

1. We include all methylation probes available after cohort-level quality control. Female analyses include autosomal and female chrX probes; male analyses include autosomal, male chrX, and male chrY probes.
2. We use sex-chromosome variants imputed using the HRC reference panel (build 37) to provide high resolution of QTL signals. The pipeline can deal with both chrX and chrY.
3. We use adapted [HASE (light branch)](https://github.com/CAWarmerdam/hase/tree/light) to analyse and meta-analyse the full surface of sex-chromosome variant associations with methylation.

### Background

A comprehensive catalogue of sex-chromosome variant-methylation associations can help identify the molecular determinants of DNA methylation and provide a resource for downstream analyses of complex traits, including Mendelian randomisation and functional annotation.

Module 16 complements the other mQTL modules in the pipeline. Module 04 analyses variants across the genome against autosomal methylation probes, and Module 05 analyses variants across the genome against chrX and chrY methylation probes. Module 16 instead restricts the genetic variants to the sex chromosomes and tests them against all available methylation probes after first stratifying individuals by sex.

Running a separate GWAS for every methylation probe using standard tools would require substantial computation and disk space. HASE performs a fast, comprehensive analysis of both _cis-_ and _trans_-associations on residualised methylation probes and produces encoded data and partial derivatives for central meta-analysis. These outputs are sent to Bristol and used in the final meta-analyses and conditional analyses.

### Setup

Module 16 uses the `light_hase` implementation in `./resources/bin/light_hase`, consistent with the current Module 04 and Module 05 workflows.

If the HASE environment has not already been created, create it using:

```bash
conda env create -f ./resources/bin/hase/environment.yml
```

Activate it when instructed (see the **Run Order** section)

The HRC build 37 reference files prepared in Module 01 must be present before running `16b`:

```bash
ls ./resources/bin/hase/data/ref-hrc.ref.gz
ls ./resources/bin/hase/data/ref-hrc.ref_info.h5
```

The scripts copy these files into `./resources/bin/light_hase/data` when required.

## Run Order

Use `-c /path/to/your/config` if your config file is not `./config`.

First, run `16a` in the standard pipeline environment in which the configured R installation is available:

```bash
./16a-prepare_chrX_all_probe_phenotypes_by_sex.sh -c /path/to/your/config
```

Activate the HASE environment and run `16b` to `16e`:

```bash
conda activate hase_py2

./16b-build_chrX_hase_by_sex.sh -c /path/to/your/config
./16c-encode_all_probes_chrX_by_sex.sh -c /path/to/your/config
./16d-singlesite_chrX_all_probe_hase.sh -c /path/to/your/config
./16e-perform_positive_control_chrXY_all_probe.sh -c /path/to/your/config
```

Before running `16f`, deactivate the HASE environment if the R installation configured for the pipeline is not available inside `hase_py2`:

```bash
conda deactivate
```

Then run the PLINK/R validation and create the Module 16 archive:

```bash
./16f-validate_chrXY_all_probe_positive_control.sh -c /path/to/your/config
./16g-tar_results.sh -c /path/to/your/config
```

Scripts `16e` and `16f` validate every available sex stratum containing `cg02883100`. The CpG may be absent from one sex-specific phenotype file, but it must be present in at least one analysable sex stratum for Module 16 to pass the final result checks.

## Script Details

### 16a Prepare sex-specific all-probe methylation phenotypes

```bash
./16a-prepare_chrX_all_probe_phenotypes_by_sex.sh -c /path/to/your/config
```

This script uses the `Sex_factor` column in `${covariates_combined}.txt`; recognised values are `F` and `M`. It intersects these samples with `${bfile}.fam` and writes samples in `.fam` order.

The script combines the methylation files produced by Module 03 as follows:

- Female phenotype: autosomal probes plus female chrX probes.
- Male phenotype: autosomal probes plus male chrX and male chrY probes.

The output files are:

```bash
${hase16_allprobes_pheno_female}/methylation_data.csv
${hase16_allprobes_pheno_male}/methylation_data.csv
```

Only the output corresponding to a sex represented in both the covariate and genotype data is required.

### 16b Prepare and map sex-stratified genotype data

```bash
conda activate hase_py2
./16b-build_chrX_hase_by_sex.sh -c /path/to/your/config
```

This script:

- Creates female and male PLINK keep files using `Sex_factor`.
- Extracts `X`, `Y`, `XY`, `PAR1` and `PAR2` from the Module 02 PLINK files.
- Standardises variant IDs, chromosome codes and reference alleles using the HRC build 37 reference.
- Converts each available sex-specific PLINK dataset to HASE format.
- Maps the converted variants to the HRC reference panel.

The sex-specific PLINK inputs are written under:

```bash
${hase16_chrx_in_female}
${hase16_chrx_in_male}
```

The converted HASE data are written under:

```bash
${hase16_chrx_converting_female}
${hase16_chrx_converting_male}
```

The mapper outputs are written under:

```bash
${hase16_chrx_mapping_female}
${hase16_chrx_mapping_male}
```

The mapper directories contain NumPy files describing reference keys, variant ordering, missing variants and allele flips.

### 16c Encode genotype and all-probe phenotype data

```bash
./16c-encode_all_probes_chrX_by_sex.sh -c /path/to/your/config
```

This script uses the converted genotypes and mapper files from `16b` together with the sex-specific phenotype files from `16a`. Female and male data are encoded independently.

The outputs are written under:

```bash
${hase16_chrx_encoding_female}
${hase16_chrx_encoding_male}
```

For each available sex, HASE creates `encode_genotype`, `encode_individuals` and `encode_phenotype` directories, together with the encoding matrices used by HASE.

### 16d Generate single-site HASE meta-analysis inputs

```bash
./16d-singlesite_chrX_all_probe_hase.sh -c /path/to/your/config
```

This script runs HASE in `single-meta` mode separately for females and males. It computes cohort-level partial derivatives and then assembles the files required by the central meta-analysis.

The intermediate partial derivatives are written under:

```bash
${hase16_chrx_single_site_female}
${hase16_chrx_single_site_male}
```

The main outputs are:

```bash
${home_directory}/results/16/meta_inputs_female
${home_directory}/results/16/meta_inputs_male
```

Each available sex-specific directory contains:

- `part_dev/`: cohort-level partial-derivative NumPy files.
- `mapping/`: HRC mapper NumPy files.
- `use_data/genotype/`: encoded genotype HDF5 files.
- `use_data/individuals/`: encoded individual HDF5 files.
- `use_data/phenotypes/`: encoded phenotype files.
- `use_data/probes/`: converted variant information in HDF5 format.

These directories are the main Module 16 inputs for the central meta-analysis.

### 16e Generate HASE positive-control results

```bash
./16e-perform_positive_control_chrXY_all_probe.sh -c /path/to/your/config
```

This script uses the meta-analysis inputs created by `16d` to run HASE `meta-classic` for the positive-control CpG `cg02883100`. It runs the analysis separately for every available sex stratum containing the CpG.

The default positive-control plotting parameters use an HRC build 37 SNP region centred on chrX:53,417,183, with a +/-100 kb window and a significance threshold of `0.001`.

HASE Feather outputs are combined into gzip-compressed CSV files and annotated with variant ID, chromosome, position, HASE beta allele and other allele. The outputs are written under:

```bash
${home_directory}/results/16/positive_control_validation/hase/female
${home_directory}/results/16/positive_control_validation/hase/male
```

The key files include:

```text
cohort_${study_name}_cg02883100.csv.gz
meta_cg02883100.csv.gz
```

### 16f Validate HASE results against PLINK

Before running this script, make sure the R installation configured for the pipeline and PLINK2 are available. If necessary, first deactivate `hase_py2`.

```bash
./16f-validate_chrXY_all_probe_positive_control.sh -c /path/to/your/config
```

This script extracts `cg02883100` from each available sex-specific phenotype file and runs an independent PLINK2 GWAS using the same sex-specific genotype data prepared by `16b`.

It then:

- Produces gzip-compressed PLINK association results.
- Produces Manhattan and QQ plots, highlighting the configured chrX positive-control region.
- Joins HASE and PLINK results by variant ID.
- Aligns the PLINK beta to the allele used for the HASE beta.
- Produces a merged comparison table and beta/standard-error comparison plots.

The PLINK outputs are written under:

```bash
${home_directory}/results/16/positive_control_validation/plink/female
${home_directory}/results/16/positive_control_validation/plink/male
```

The key PLINK result for each analysed sex is:

```text
positive_control_${sex}_cg02883100.PHENO1.glm.linear.gz
```

The HASE-vs-PLINK comparison tables and plots are written in the corresponding sex-specific directories under:

```bash
${home_directory}/results/16/positive_control_validation/hase
```

The merged comparison table for each analysed sex is:

```text
${study_name}_${sex}_cg02883100.merged.tsv.gz
```

### 16g Archive Module 16 results

```bash
./16g-tar_results.sh -c /path/to/your/config
```

This script archives the Module 16 meta-analysis inputs, positive-control validation outputs, logs and pipeline configuration as:

```bash
${home_directory}/results/${study_name}_16.tgz
```

The intermediate HASE Feather files under the positive-control `run/` directories are excluded from the archive. The combined HASE CSV files, PLINK results and HASE-vs-PLINK comparisons are retained.

# Check and upload results

To check that all scripts completed and all required outputs are present, run:

```bash
./check_upload.sh 16 check
```

If you use a non-default config file, place the `-c` option before the section and action:

```bash
./check_upload.sh -c /path/to/your/config 16 check
```

Successful completion prints:

```text
Section 16 has been successfully completed!
```

Upload the results using:

```bash
./check_upload.sh 16 upload
```

or, with a non-default config:

```bash
./check_upload.sh -c /path/to/your/config 16 upload
```

The upload workflow checks the logs and outputs, generates checksums, encrypts the Module 16 archive and configuration, and uploads them to the Bristol SFTP server. Depending on the local authentication setup, you may be asked to confirm the upload or enter your SFTP credentials.

The main encrypted result files are:

```text
${home_directory}/results/${study_name}_16.tgz.aes
${home_directory}/results/${study_name}_16.md5sum
```

The encrypted configuration archive and its checksum are stored under `${home_directory}/results/config/`.
