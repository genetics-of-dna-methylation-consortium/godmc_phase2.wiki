# MODULE STATUS

**Developers:** Bas Heijmans & Anh Nguyen

**Scripts status:** In development

**Prerequisite scripts:** _scripts 00, 01, 02, 03_

**Data upload method:** Manual upload to GoogleDrive.

### Background 
A primary role for epigenetic mechanisms, and in particular DNA methylation, is the inactivation of one copy of the X chromosome in females to maintain dosage equivalence between females who carry two copies of the X chromosome, and males who carry a single copy. The identification of autosomal genetic variants affecting chromosome X methylation in females can shed light on the genes and processes involved in X inactivation. Indeed, an analysis of 1867 female and 1398 male samples profiled using the 450k array identified three female-specific loci associated with DNA methylation in regions variably escaping X-chromosome inactivation ([Luijk et al. Nature Communications 2018](https://doi.org/10.1038/s41467-018-05714-3)).

### Inclusion criteria
1. We include all chrX and Y DNA methylation sites covered by the EPIC array. 
2. We will use variants imputed by the HRC reference panel (build 37) to again give a greater resolution on QTL signals.
3. We will use a new methodology, [HASE](https://github.com/roshchupkin/hase), which means we can save and ultimately meta-analyse the full surface of mQTLs for the chrX and Y probes.

### Strategy
To create a saturated catalog of genetic effects on DNA methylation of the sex chromosomes, we will extend our analysis to an approximately ten-fold increased sample size and the EPIC array interrogating twice the number of CpGs in GoDMC phase 2. Also, we will include chromosome Y and include both trans- and cis-effects.

* Use HASE software to perform meQTL analysis of chrX probes against all SNPs for females only
* Use HASE software to perform meQTL analysis of chrX and Y probes against all SNPs for males only

### Setup
We have developed a new python 2.7 compatible version of HASE (light hase) for this project which you can find in the `./resources/bin/hase` folder. This is a different HASE version as used in module 04.

```
#Create the Conda Environment
conda env create -f ./resources/bin/hase/environment.yml
conda activate hase_py2
```

### Convert to HASE format
We need to generate the correct format for the MeQTL analysis software (HASE). To convert PLINK to HASE format, you need to run the following script from your home directory:



``` 
    ./05a-preparation.sh
```

This script will copy the PLINK files from script 02 to `/processed_data/hase/hase_in_female` and `/processed_data/hase/hase_in_male`. It then converts the data into h5 files into "genotype", "individuals" and "probes" directory in `/processed_data/hase/hase_converting_female` and `/processed_data/hase/hase_converting_male`.

### Create mapper files

Next we need to run two scripts to map the converted data to the HRC reference panel. 

First we need to check that the reference panel files `ref-hrc.ref.gz` and `ref-hrc.ref_info.h5` have been downloaded in step 01:

```
ls ./resources/bin/hase/data
```

Then we need to run
```
./05b-encoding_sexchr_CpG.sh
```
to solve issues with variant names and flipped alleles.

Next we will map the files to the HRC reference file.
```
./05c-single-site-analysis.sh
```

This will generate the following files:

```
source config
ls -l ${hase_mapping_female}
ls -l ${hase_mapping_male}
```

- `flip_{reference panel name}_{study name}.npy` - info about flipped alleles
- `keys_{reference panel name}_{study name}.npy` - reference variants names
- `values_{reference panel name}_{study name}.npy` -info for HASE about missed variants and order

### Encoding data

So far it has not been possible to run a full surface mQTL meta-analysis across multiple cohorts due to the massive file sizes. Therefore HASE implemented the encode method (HD partial derivatives) to reduce file size. This method does not exchange private data. More details in [HASE paper](https://doi.org/10.1038/srep36076)

```
./05d-encoding.sh
```

HASE will create several directories in `ls ${hase_encoding_female}` and `ls ${hase_encoding_male}` : `encode_genotype`, `encode_individuals`, `encode_phenotype`. Additionally it will save two numpy files `F.npy` and `F_inv.npy` - matrix, which were used to encode data.

### Single site analysis

Single site analysis means computing only partial derivatives for sharing with central site, therefore significantly reduces computational time.

```
./05e-single-site-analysis.sh
```

HASE will create several numpy files in the `${hase_single_site_female}` and ${hase_single_site_male} folder. These files contain partial derivatives, which will be shared with central site for the meta-analysis.

We will tar the results before uploading.

```
./05f-tar_results.sh
```

### Upload the results

To check that everything ran successfully, please run:

```
./check_upload.sh 05 check
```

This should tell you that `Section 04 has been successfully completed!`. Now please upload the results like this:

```
./check_upload.sh 04 upload
```

It will make sure everything looks correct and connect to the sftp server. It will request your password (this should have been provided to you along with your username). Once you have entered your password it will upload the results files from section 04.

