# MODULE STATUS

**Developer:** Toby Clark

**Scripts status:** In development

**Prerequisite scripts:** _scripts 00, 01, 02a, 03a

**Data upload method:** pending

## Background

Linkage disequilibrium (LD) is the non-random association of alleles at different loci within the population. A consequence of LD is that meQTLs from module 04 are not necessarily causal for changes in methylation at their target CpGs - they may just be in LD with the true causal SNP. Calculating federated in-sample LD across the cohorts will enable us to more accurately determine causal meQTLs across cohorts.

## Strategy

By creating sufficient statistics from each cohort, we will be able to create a true federated LD object centrally without access to individual cohort genotypes. Specifically, within a 1Mb window around each variant, we export the relevant entries of $\text{X}^\top \text{X}$, the cross-product of the genotype matrix $\text{X}$, which can be summed centrally across cohorts and converted into correlation to give a pooled LD matrix.

The first release is autosomal only, using the cleaned genotype data from module 02. As LD files are very large, we break them into chunks and calculate statistics per chromosome before uploading and deleting to reduce disk requirements.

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

### Set run parameters

For Section 15 runs, we recommend setting `ld_hail_driver_memory_gb="32"` in your config and requesting at least 48-64 GB total job memory. If you are able to increase job memory, you can increase driver memory accordingly. The default core count `ld_hail_local_cores` is set to 8, only try increasing this if you have additional memory as it increases memory pressure and may not increase speed in some settings.
