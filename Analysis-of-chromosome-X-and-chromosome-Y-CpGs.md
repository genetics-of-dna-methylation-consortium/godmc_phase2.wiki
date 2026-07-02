# MODULE STATUS

**Developers:** Bas Heijmans & Anh Nguyen & Xiaopu Zhang & Haotian Tang & Josine Min

**Scripts status:** Release in July 2026

**Prerequisite scripts:** _scripts 00, 01, 02, 03_

**Data upload method:** Manual upload to GoogleDrive.

### Summary

Module 05 performs sex-stratified meQTL analysis for sex-chromosome methylation probes using HRC-imputed SNPs.

The analysis is split by sex because chromosome X genotype data have sex-specific ploidy and coding considerations. Female and male samples are therefore processed separately from the genotype preparation step onwards.

### In this module:

- Female samples are analysed for chrX methylation probes.
- Male samples are analysed for chrX and chrY methylation probes.
- Genetic variants are mapped to the HRC reference panel.
- HASE is used to generate encoded single-site meta-analysis inputs.
- Optional positive-control validation scripts compare HASE output against a PLINK-based GWAS for one selected CpG.

### Inclusion criteria
1. We include all chrX and Y DNA methylation sites covered by the EPIC array. 
2. We will use variants imputed by the HRC reference panel (build 37) to again give a greater resolution on QTL signals.
3. We will use a new methodology, [HASE](https://github.com/roshchupkin/hase), which means we can save and ultimately meta-analyse the full surface of mQTLs for the chrX and Y probes.


### Background 
A primary role for epigenetic mechanisms, and in particular DNA methylation, is the inactivation of one copy of the X chromosome in females to maintain dosage equivalence between females who carry two copies of the X chromosome, and males who carry a single copy. The identification of autosomal genetic variants affecting chromosome X methylation in females can shed light on the genes and processes involved in X inactivation. Indeed, an analysis of 1867 female and 1398 male samples profiled using the 450k array identified three female-specific loci associated with DNA methylation in regions variably escaping X-chromosome inactivation ([Luijk et al. Nature Communications 2018](https://doi.org/10.1038/s41467-018-05714-3)).

### Strategy
To create a saturated catalog of genetic effects on DNA methylation of the sex chromosomes, we will extend our analysis to an approximately ten-fold increased sample size and the EPIC array interrogating twice the number of CpGs in GoDMC phase 2. Also, we will include chromosome Y and include both trans- and cis-effects.

* Use HASE software to perform meQTL analysis of chrX probes against all SNPs for females only
* Use HASE software to perform meQTL analysis of chrX and Y probes against all SNPs for males only

### Setup
We have developed a new Python 2.7-compatible version of HASE (light hase) for this project, which you can find in the `./resources/bin/light_hase` folder. This is a different HASE version, as used in module 04.

```
#Create the Conda Environment
conda env create -f ./resources/bin/hase/environment.yml
conda activate hase_py2
```

### Convert to HASE format and create mapper files
First, we need to check that the reference panel files `ref-hrc.ref.gz` and `ref-hrc.ref_info.h5` have been downloaded in step 01:
```
ls ./resources/bin/hase/data
```

We need to generate the correct format for the MeQTL analysis software (HASE) and map the converted data to the HRC reference panel.

To do this, you need to run the following script from your home directory:

``` 
./05a-preparation.sh
```
If your config file is not in the home directory, please use (this also applies to other scripts in Module 05):
```
./05a-preparation.sh -c /path/to/your/config
```
This script will copy the PLINK files from script 02 to `/processed_data/hase/hase_in_female` and `/processed_data/hase/hase_in_male`. It then converts the data into H5 files into "genotype", "individuals,", and "probes" directories in `/processed_data/hase/hase_converting_female` and `/processed_data/hase/hase_converting_male`.  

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

### Encoding data

So far it has not been possible to run a full surface mQTL meta-analysis across multiple cohorts due to the massive file sizes. Therefore HASE implemented the encode method (HD partial derivatives) to reduce file size. This method does not exchange private data. More details in [HASE paper](https://doi.org/10.1038/srep36076)

```
./05b-encoding_sexchr_CpG.sh
```

HASE will create several directories in `ls ${hase_encoding_female}` and `ls ${hase_encoding_male}` : `encode_genotype`, `encode_individuals`, `encode_phenotype`. Additionally it will save two numpy files `F.npy` and `F_inv.npy` - matrix, which were used to encode data.

### Single site analysis

Single site analysis means computing only partial derivatives for sharing with central site, therefore significantly reduces computational time.

```
./05c-single-site-analysis.sh
```

HASE will create several numpy files in the `${hase_single_site_female}` and ${hase_single_site_male} folder. These files contain partial derivatives, which will be shared with central site for the meta-analysis.

# Check, compress and encrypt results files for upload

To check that everything ran successfully and compress all the output files from 05, please run:

```
./05d-check_compress_data.sh -c /path/to/your/config/file
```

This indicates that two compressed files, namely `XXX_${study_name}.tgz.md5sum` and `XXX_${study_name}.tgz.gpg`, have been successfully generated and are now ready for upload to the GoogleDrive. Please follow the steps below to finish the upload:

1. Please download them to your local machine first;
2. Please upload the `XXX_${study_name}.tgz.md5sum` and `XXX_${study_name}.tgz.gpg` via this link `https://drive.google.com/drive/folders/1q1djBVG5ms-Ud3btZmIf_YHHnjgphxem?usp=share_link`;

Please note that this step replaces the need to use the `check_upload.sh` script. 

Thank you so much. We hope you've enjoyed running our pipeline.

