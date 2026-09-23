# MODULE STATUS

**Developer:** Toby Clark

**Scripts status:** Ready. Please upload your results before Oct 31th, 2026

**Prerequisite scripts:** _scripts 00, 01, 02a, 03a

**Data upload method:** Automated https upload to Imperial DSI server - contact Toby Clark ([toby.clark25@imperial.ac.uk](mailto:toby.clark25@imperial.ac.uk)) for access password.

## Inclusion Criteria

Cohorts with EPIC array data and over 300 participants which contributed to the meQTL dataset.

## Background

Linkage disequilibrium (LD) is the non-random association of alleles at different loci within the population. A consequence of LD is that meQTLs from module 04 are not necessarily causal for changes in methylation at their target CpGs - they may just be in LD with the true causal SNP. Calculating federated in-sample LD across the cohorts will enable us to more accurately determine causal meQTLs across cohorts.

## Strategy

By creating sufficient statistics from each cohort, we will be able to create a true LD matrix centrally without access to individual cohort genotypes. Specifically, within a 1Mb window around each variant, we export the relevant entries of $\text{X}^\top \text{X}$, the cross-product of the genotype matrix $\text{X}$, which can be summed centrally across cohorts and converted into correlation to give a pooled LD matrix. We will also collect the counts of each variant in the cohort to enable us to mean-centre the final central LD matrix.

The collected cohort-level statistics have no identifiers or participant-level genotype data. The original genotype matrix is not recoverable from these statistics alone. Cohort-level files will only be accessed centrally to combine them into the main matrix, at which point they will be deleted.

The first release is autosomal only, using the cleaned genotype data from module 02. As LD files are very large, we break them into chunks and calculate statistics per chromosome before uploading and deleting to reduce disk requirements. For the largest cohorts, per-chromosome files may exceed 100GB, so please ensure there is sufficient storage space before running. If chr1 runs successfully, the other chromosomes should have smaller files.

## Setup

### Set up your environment for running Hail:

Use conda to create the environment as in module 04 (see [conda installation guide](https://docs.conda.io/projects/conda/en/latest/user-guide/install/index.html)). In your godmc_phase2 directory, please run:
```bash
conda env create -f ./resources/genetics/hail_env.yml
```
This environment will use ~4.1 GB of storage.

### Check successful hail install
```bash
conda activate hail_env
pip list | grep hail
```
This should show: `hail 0.2.135`

### Set up GpG passphrase
As this section of the pipeline uploads multiple files, it's easiest to store your GpG passphrase so that encryption can be run within the pipeline. Save the same key as you've used in other stages of the pipeline to somewhere outside the GoDMC directory, and add the location to your config file.

```bash
mkdir -p "${HOME}/.godmc"
nano "${HOME}/.godmc/gpg.pass"
```
Add your GpG passphrase (the encryption password sent to you when you registered your cohort) to the first line of the file, then add the file location to your config:
```bash
ld_gpg_passphrase_file="${HOME}/.godmc/gpg.pass"
```

### Set up upload password

We can store the upload password for the Imperial server in the same way (this is different to Bristol sftp so if you have not received this please email [toby.clark25@imperial.ac.uk](mailto:toby.clark25@imperial.ac.uk) to be sent it:
```bash
nano "${HOME}/.godmc/godmc15_upload.pass"
```
Add the password to the first line of the file, then update permissions of both passwords:
```bash
chmod 600 "${HOME}/godmc_gpg.pass" "${HOME}/godmc15_upload.pass"
```
Now, add the file location to your config.
```bash
ld_upload_password_file="${HOME}/.godmc/godmc15_upload.pass"
```

## Run order

Use -c /path/to/your/config if your config file is not ./config.

As running may create large files in larger cohorts, we recommend running the pipeline per chromosome before cleaning up disk. Example below is for chromosome 1:

```bash
conda activate hail_env

export ld_chromosome=1

./15a-ld_prepare_stats.sh -c /path/to/your/config
./15b-ld_compress_data.sh -c /path/to/your/config
./check_upload.sh 15  -c /path/to/your/config check
./check_upload.sh 15  -c /path/to/your/config upload
./check_upload.sh 15  -c /path/to/your/config cleanup
```
After running chromosome 1, change to chromosome 2 and repeat, continuing for all 22 autosomes.

## Script Details

### 15a-ld_prepare_stats.sh
```bash
./15a-ld_prepare_stats.sh -c /path/to/your/config
```

This script prepares the cohort-level LD stats for a single chromosome.

The script:
 - Reads the cleaned PLINK genotype files and aligns to the meQTL sample set.
 - Selects suitable biallelic SNPs from the requested chromosome.
 - Imputes missing genotype calls using the cohort mean.
 - Calculates the cohort-level LD sufficient statistics with a 1 Mb radius in chunks.
 - Saves sufficient statistics to disk.

The output files are written to `results/15/cohort_stats/chrC`, and are:
```bash
manifest.json
variants.tsv.gz
A_blocks/
B.npy
D.npy
checksums.json
qc_report.txt
.prepared
```
`A_blocks/` contains the chunks of the large cross-product matrix, `B.npy` contains the per-variant sample sizes and `D.npy` contains the overall sample size. `.prepared` is written to confirm the chromosome has completed successfully.

### 15b-ld_compress_data.sh
```bash
./15b-ld_compress_data.sh -c /path/to/your/config
```
This script checks, packages and encrypts the outputs from 15a.

The script:
 - Checks all expected files are present and verifies checksums.
 - Packages and encrypts LD chunks and scaffold files.
 - Cleans up the unencrypted files.

The encrypted files are placed in `results/15/upload`, with each `.tgz.aes` file having a corresponding `.md5sum` checksum. Each LD chunk is stored separately so that individual file uploads are manageable.

## Checking and uploading results

To check that all scripts have been completed successfully, run (with `ld_chromosome=<chromosome>` set):

```bash
./check_upload.sh 15 check
```
If you used a non-default config, add your config file after the script name:
```bash
./check_upload.sh -c /path/to/your/config 15 check
```
Successful completion will print:
```bash
Section 15 has been successfully completed!
```
Then, upload per-chromosome results:
```bash
./check_upload.sh 15 upload
```
Or with a non-default config:
```bash
./check_upload.sh -c /path/to/your/config 15 upload
```
Finally, if you have storage constraints, you can optionally clean up the uploaded files:
```bash
./check_upload.sh 15 cleanup
```
Or with a non-default config:
```bash
./check_upload.sh -c /path/to/your/config 15 cleanup
```
Together, this will check results, upload statistics to the Imperial server (using the password you previously saved) then clean up potentially large leftover files.

Thank you for running this module!

