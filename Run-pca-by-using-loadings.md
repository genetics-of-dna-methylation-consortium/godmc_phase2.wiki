# MODULE STATUS

**Developers:** Haotian Tang and Josine Min

**Scripts status:** In development 

**Prerequisite scripts:** 00-setup_folders.sh, 01-check_data.sh

**Data upload method:**

### Background
Principal Component Analysis (PCA) is conducted in 02a script, by only using the cohort data itself. Some cohorts may show a V-shape cluster or an unwell-clustered pattern for their sample when plotting a scatter plot of PC1 vs PC2. Here we use PCA loadings built from the unrelated and qualified samples of gnomad v3.1.2. The loadings SNPs are selected based on [the global biobank loadings](https://github.com/globalbiobankmeta/pca_projection), but with a strict LD pruning process (r2 = 0.1, window = 10000000 and [high LD regions removed](https://github.com/GrindeLab/PCA)). The Python package needed here is [hail](https://hail.is/docs/0.2/index.html).

### The following files are required to conduct this module:
hgdp_tgp_unrel_pass_filtGBMI_strictpruned_scores.tsv\
release_3.1.2_vcf_genomes_gnomad.genomes.v3.1.2.hgdp_1kg_subset_sample_meta.tsv.bgz \
references_grch37_to_grch38.over.chain.gz \
hgdp_tgp_unrel_pass_filtGBMI_strictpruned_loadings.tsv \
hail_env.yml
#### To download these files, please run under your godmc_phase2 repository:
```
git fetch origin
git checkout pca_loadings
```

### Create environment for hail using mamba 
We recommend you use mamba, but if you use conda, please replace conda with mamba.
In your godmc_phase2 directory, please run:
```
mamba env create -f ./resources/genetics/hail_env.yml
```
If you are using your own Python 3, please ensure the version is at least Python 3.9 or later and specify the Python3 directory in your config file. Please refer to [hail installation](https://hail.is/docs/0.2/getting_started.html).

### To run pca by using loadings, execute the following script:
```
./01b-pca_loadings.sh
```