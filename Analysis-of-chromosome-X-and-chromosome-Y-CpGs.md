# MODULE STATUS

**Developers:** Bas Heijmans & Anh Nguyen & Xiaopu Zhang & Haotian Tang & Josine Min

**Scripts status:** Release in July 2026

**Prerequisite scripts:** _scripts 00, 01, 02, 03_

**Input data requirement:** EPICv1 & EPICv2

**Data upload method:** Manual upload to GoogleDrive. Please contact Anh Nguyen (h.a.nguyen@lumc.nl) for access.

## Summary

Module 05 runs sex-stratified meQTL analysis for sex-chromosome methylation probes.

- Females: chrX methylation probes against all SNPs.
- Males: chrX and chrY methylation probes against all SNPs.
- Genotypes are split by sex before HASE processing.
- `05d` and `05e` are required validation steps if `cg06307153` is present in the methylation data.

### In this module:

- Female samples are analysed for chrX methylation probes.
- Male samples are analysed for chrX and chrY methylation probes.
- Genetic variants are mapped to the HRC reference panel.
- HASE is used to generate shareable meta-analysis inputs without sharing individual-level genotype or methylation data.
- Required positive-control validation scripts compare HASE output against a PLINK-based GWAS for cg06307153 (if cg06307153 is available).

### Inclusion criteria
1. We include all chrX and Y DNA methylation sites covered by the EPIC array. 
2. We will use variants imputed by the HRC reference panel (build 37) to again give a greater resolution on QTL signals.
3. We will use a new methodology, [HASE](https://github.com/roshchupkin/hase), which means we can save and ultimately meta-analyse the full surface of mQTLs for the chrX and Y probes.


### Background 
A primary role for epigenetic mechanisms, and in particular DNA methylation, is the inactivation of one copy of the X chromosome in females to maintain dosage equivalence between females who carry two copies of the X chromosome, and males who carry a single copy. The identification of autosomal genetic variants affecting chromosome X methylation in females can shed light on the genes and processes involved in X inactivation. Indeed, an analysis of 1867 female and 1398 male samples profiled using the 450k array identified three female-specific loci associated with DNA methylation in regions variably escaping X-chromosome inactivation ([Luijk et al. Nature Communications 2018](https://doi.org/10.1038/s41467-018-05714-3)).

### Setup
We have developed a new Python 2.7-compatible version of HASE (light_hase) for this project, which you can find in the `./resources/bin/light_hase` folder. This is a different HASE version, as used in module 04.

```
#Create the Conda Environment
conda env create -f ./resources/bin/hase/environment.yml
conda activate hase_py2
```

## Run Order
Use `-c /path/to/your/config` if your config file is not `./config` and 

Run the Module 05 scripts in this order:

```bash
conda activate hase_py2

./05a-preparation.sh -c /path/to/your/config
./05b-encoding_sexchr_CpG.sh -c /path/to/your/config
./05c-single-site-analysis.sh -c /path/to/your/config
./05d-perform_positive_control_sexchr.sh -c /path/to/your/config
```

Before running `05e`, deactivate the HASE environment if your configured R setup is not available inside `hase_py2`:

```bash
conda deactivate
```

Then run:

```bash
./05e-validate-sexchr-meta-classic.sh -c /path/to/your/config
```

Scripts `05d` and `05e` are required validation steps when the configured positive-control CpG is present in the methylation data.


## Script Details
### 05a Prepare sex-stratified genotype data
First, we need to check that the reference panel files `ref-hrc.ref.gz` and `ref-hrc.ref_info.h5` have been downloaded in step 01:
```
ls ./resources/bin/hase/data
```

We need to generate the correct format for the MeQTL analysis software (HASE) and map the converted data to the HRC reference panel.

To do this, you need to run the following script from your home directory:

``` 
./05a-preparation.sh
```
This script will copy the PLINK files from Module 02 to `/processed_data/hase/hase_in_female` and `/processed_data/hase/hase_in_male`. It then converts the data into H5 files into "genotype", "individuals,", and "probes" directories in `/processed_data/hase/hase_converting_female` and `/processed_data/hase/hase_converting_male`.  

It will save information about mapping here:

```
source config
ls -l ${hase_mapping_female}
ls -l ${hase_mapping_male}
```

The script will print a summary of the overlap of the genotype data with the reference panel and will create three files:

- `flip_{reference panel name}_{study name}.npy` - info about flipped alleles
- `keys_{reference panel name}_{study name}.npy` - reference variants names
- `values_{reference panel name}_{study name}.npy` -info for HASE about missed variants and order

### 05b Encode sex-chromosome methylation phenotypes

So far it has not been possible to run a full surface mQTL meta-analysis across multiple cohorts due to the massive file sizes. Therefore HASE implemented the encode method (HD partial derivatives) to reduce file size. This method does not exchange private data. More details in [HASE paper](https://doi.org/10.1038/srep36076)

```
./05b-encoding_sexchr_CpG.sh
```

HASE will create several directories in `ls ${hase_encoding_female}` and `ls ${hase_encoding_male}` : `encode_genotype`, `encode_individuals`, `encode_phenotype`. Additionally, it will save two NumPy files `F.npy` and `F_inv.npy` - matrix, which were used to encode data.

### 05c Generate single-site HASE meta-analysis inputs

Single site analysis means computing only partial derivatives for sharing with central site, therefore significantly reducing computational time.

```
./05c-single-site-analysis.sh
```

HASE will create several NumPy files in the `${hase_single_site_female}` and ${hase_single_site_male} folder. These files contain partial derivatives, which will be shared with central site for the meta-analysis.

### 05d Generate HASE positive-control results

This step generates HASE meta-classic results for the positive-control CpG `cg06307153`.

Run this script after `05c` if `cg06307153` is present in your methylation data:

```bash
./05d-perform_positive_control_sexchr.sh
```

This script uses the meta-analysis input folders created by `05c` and runs the positive-control CpG separately for females and males by using HASE.

The output is written to:

```bash
${home_directory}/results/05/sexchr_positive_control_validation/hase
```

### 05e Validate HASE results against PLINK

This step runs a direct PLINK2 GWAS for the same positive-control CpG and compares the PLINK result with the HASE result from `05d`.

If R is not available inside the `hase_py2` environment, deactivate the environment before running `05e`:

```bash
conda deactivate
```

```bash
./05e-validate-sexchr-meta-classic.sh
```
This script generates PLINK results, Manhattan plots, QQ plots, and HASE-vs-PLINK beta/se comparison plots.

The output is written to:

```bash
${home_directory}/results/05/sexchr_positive_control_validation
```

# Check, compress and encrypt results files for upload

To check that everything ran successfully and compress all the output files from 05, please run:

```
./05f-check_compress_data.sh -c /path/to/your/config/file
```
As you run this script, an encryption password will be requested. Please enter your encryption password (provided along with your username). 

Once this script finishes running, two compressed files in your `${home_directory}/results`, namely `05_${study_name}.tgz.md5sum` and `05_${study_name}.tgz.gpg`, will have been successfully generated and are now ready for upload to Google Drive. Please follow the steps below to finish the upload:

1. Please download them to your local machine first;
2. Please request access to the Google Drive (`https://drive.google.com/drive/folders/1q1djBVG5ms-Ud3btZmIf_YHHnjgphxem?usp=share_link`) directly or contact Anh Nguyen (h.a.nguyen@lumc.nl) for access.
3. Once access is granted, please upload the `05_${study_name}.tgz.md5sum` and `05_${study_name}.tgz.gpg`.

Please note that this step replaces the need to use the `check_upload.sh` script. 

Thank you so much. We hope you've enjoyed running our pipeline.

