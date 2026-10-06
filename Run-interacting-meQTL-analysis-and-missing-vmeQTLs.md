# MODULE STATUS

**Developers:** Xiaopu Zhang (xiaopu.1.zhang@kcl.ac.uk)

**Scripts status:** Ready. Please upload your results before **Oct 30th, 2026**

**Prerequisite scripts:** 01, 02, 03

**Data upload method:** Automated upload to sftp to Bristol

Please contact Xiaopu Zhang (xiaopu.1.zhang@kcl.ac.uk) if you have any queries.

## Background
Genetic associations may change under certain conditions, for example, there may be sex-specific, age-specific, or cell type-specific effects. We can test such effects by fitting interactions between age/sex/cell-type and genotype. Given that the genome-wide interaction analysis brings a heavy computational burden, we used the approach to identify vmeQTLs ([Zhang et al., 2026](https://link.springer.com/article/10.1186/s13059-026-03947-w)) to shortlist a candidate list of SNPs and CpGs involved in interaction analysis from [module 07](https://github.com/genetics-of-dna-methylation-consortium/godmc_phase2/wiki/Run-variance-meQTL-analysis).

## Inclusion criteria
Cohorts with **EPIC v1** data are encouraged to participate; prior participation in module 07 (now closed) is **NOT** mandatory.

## Strategy
Module 06 conducts cis- interaction analysis for variance methylation quantitative trait loci (vmeQTLs) from module 07 meta-analysis. As well as trans- vmeQTL identification and interaction analysis on candidate CpGs and SNPs.

* Interaction analysis: performed using a [modified version of tensorQTL](https://github.com/ZXiaopu/tensorqtl_godmc)(the original version of tensorQTL can be found [here](https://github.com/broadinstitute/tensorqtl/tree/master)).
* Environmental factors: include age, sex, age×sex, age2, age2×sex, smoking, BMI, cell-type proportions, and genetic principal components (PCs).
* Templates: Job submission templates for all steps are located in `[godmc_scripts_path]/submission_scripts_template/`.

Two benchmark cohorts for running time

<img width="810" height="405" alt="Screenshot 2026-09-15 at 16 20 55" src="https://github.com/user-attachments/assets/512cf57f-507f-4b14-825e-18c679b41866" />



## Setup
### 1. Create the tensorQTL mamba environment 
```bash
cd [godmc_scripts_path]
mamba env create -f ./resources/bin/tensorqtl/tensorqtl_env.yml
mamba activate tensorqtl_godmc
```
* conda did not work well to create the environment in our test. mamba is faster than conda as well. you can find details about installing mamba through conda [here](https://anaconda.org/channels/conda-forge/packages/mamba/overview).
### 2. Prepare the BMI file
Create a tab-delimited BMI file at `[godmc_scripts_path]/input_data/BMI.txt` with columns `IID` and `BMI`. Fill missing values with NA
```
IID BMI
1 25
2 27.1
3 NA
...
```
* If you do not have BMI information, keep the header with no data rows.
```
IID BMI
```
### 3. Update config file
```
BMI="${home_directory}/input_data/BMI.txt"
R_directory="/path/to/your/R/bin/"
prune_sub="5"
``` 
* suggestions to set prune_sub. N(samples) ~ 1500, set prune_sub=5. N (samples) > 7000, set prune_sub=50. For more details about how prune_sub affects your running time, see [here](https://github.com/genetics-of-dna-methylation-consortium/godmc_phase2/wiki/Module-06-troubleshooting-&-User-Guide).

### 4. Install R packages if they are not available
```
install.packages("future.apply")
install.packages("data.table")
install.packages("arrow")
if (!require("BiocManager", quietly = TRUE))
	install.packages("BiocManager")
if (!require("remotes"))
	install.packages("remotes") 
remotes::install_github("perishky/meffil")
```

## Pipeline Execution
### 06a-process_input_data.sh
This script prepares and processes the input data for module 06, including genotype, DNA methylation, and environmental factor data.

**Execution**

`bash ./06a-process_input_data.sh`

**Verification Checklist**
```
# Verify expected output counts
ls ./processed_data/genetic_data/tabfile/data.tab.*.bed | wc -l # must equal ${genetic_chunk} in config file
ls ./processed_data/genetic_data/tabfile/data.chr*.bed | wc -l # must equal 22
ls ./processed_data/genetic_data/tabfile/data.prunedSNPs.chr*.chunk*.bed # must equal 22*${prune_sub}
ls ./processed_data/genetic_data/tabfile/data.vQTLs.bed 
ls ./results/06/E_summary.csv
ls ./results/06/E_plots.pdf

# Check log file for completion
grep "successfully" results/06/logs_a/log.txt
```

### 06b-missing_association.sh
Reruns 33,856 CpGs missed by DRM and SVLM in module 07 due to limitations of the older version of OSCA.

* Cohorts included in the module 07 meta-analysis should run this script. Please skip 06b if your cohort has not been included. Script 06 automatically checks whether your cohort is included or not. 

The cohort list was in `./resources/methylation/vmeQTL/vmeQTL_phase1_cohort_list.txt`. If you have any doubts, please contact [Xiaopu](xiaopu.1.zhang@kcl.ac.uk).

**Execution**

Target chromosomes: 1–12 and 16–20 (these CpGs do not exist on chromosomes 13–15 or 21–22).

`bash 06b-missing_associations.sh [chr]`

You can find a template to run 06b at `./submission_scripts_template/godmc_06b_template.sh`

**Verification Checklist**
```
# Verify log file completion
grep "successfully" results/06/logs_b/log.txt

# Ensure temporary OSCA folders are cleaned up
ls -d ${scripts_directory}/oscatmp_* # Should return no directories
```

### 06c-interaction_cis.sh
This script runs GxE interaction analysis on candidate SNPs and CpGs from module 07 meta-analysis results (~128K CpGs). 

Thresholds for 06c
Environmental factors (Age, Sex, BMI, etc.): Retains all results (P = 1).
Genetic PCs: Retains P < 5e-8 (screens for potential epistasis).

**Execution**
```
mamba activate tensorqtl_godmc
bash ./submission_scripts_template/godmc_06c_template.sh
```

This script performs cis-analysis, we submit jobs by chromosome to save time for screening the SNPs for candidate CpGs. `./submission_scripts_template/godmc_06c_template.sh` provides an example of how to do it.

**Verification & Failure Recovery**
```
cd results/06/logs_c
# Check total successful jobs
grep "successfully" log.txt* | wc -l # should be the same number as log.txt*

# Identify failed log files
find . -type f -exec grep -L "successfully" {} + # log file shows up means they are failed

# Resubmit failed job (Example: if log.txt_genetic9_chr2 is failed, resubmit chunk 9, chr 2)
sbatch 06c-interaction_cis.sh 9 2
```

### 06d.vmeQTL_detection_candidateSNPs.sh
We have collected the summary statistics from 14 previous variance QTL analyses, observing 1,375 vQTLs. 06d tests 1,375 candidate vQTLs against all EPIC probes using OSCA (BF, DRM, SVLM).

**Execution**
```
bash 06d-vmeQTL_detection_candidateSNPs.sh BF [chr]
bash 06d-vmeQTL_detection_candidateSNPs.sh drm [chr]
bash 06d-vmeQTL_detection_candidateSNPs.sh svlm [chr]
```
You can find a template to run 06d at `./submission_scripts_template/godmc_06d_template.sh`

**Verification & Failure Recovery:**
```
cd results/06/logs_d

grep "successfully" log.txt* | wc -l # should be the same number as log.txt*

# Identify failed jobs
find . -type f -exec grep -L "successfully" {} + # log file shows up means they are failed

# Resubmit failed job (Example: if ./log.txt_methodsvlm_chr19 failed, the job on chr19 method svlm was failed, needs to resubmit)
sbatch 06d-vmeQTL_detection_candidateSNPs.sh svlm 19
```

### 06e-vmeQTL_detection_candidateCpGs.sh / 06e-vmeQTL_detection_candidateCpGs_largeCohort.sh
06e runs the vmeQTL detection on the 2,278 CpGs against genome-wide pruned SNPs using BF, DRM, and SVLM methods

*Performance tips: For cohorts with N>1400 and using an HRC imputation panel, or with limited computational resources, BF will run slowly using 06e-vmeQTL_detection_candidateCpGs.sh. Use 06e-vmeQTL_detection_candidateCpGs_largeCohort.sh to chunk jobs for BF. Using 06e-vmeQTL_detection_candidateCpGs.sh for DRM and SVLM. For more details, see [here](https://github.com/genetics-of-dna-methylation-consortium/godmc_phase2/wiki/Module-06-troubleshooting-&-User-Guide)

**Execution**
```
bash 06e-vmeQTL_detection_candidateCpGs.sh BF [chr] [1-prune_sub]
bash 06e-vmeQTL_detection_candidateCpGs.sh drm [chr]
bash 06e-vmeQTL_detection_candidateCpGs.sh svlm [chr]
```
You can find a template to run 06e at `./submission_scripts_template/godmc_06e_template.sh` and `./submission_scripts_template/godmc_06e_largeCohort_template.sh`

**Verification & Failure Recovery**
```
cd results/06/logs_e
grep "successfully" log.txt* | wc -l # should be the same number as log.txt*
# Identify failed jobs
find . -type f -exec grep -L "successfully" {} + # log file shows up means they are failed

# Resubmit failed job (Example: if ./log.txt_methodsvlm_chr19 failed, the job on chr19 method svlm was failed, needs to resubmit)
sbatch 06e-vmeQTL_detection_candidateCpGs.sh svlm 19
```
 
### 06f-interaction_trans_candidateSNPs.sh
Follow-up trans-interaction analysis on 1,375 vQTLs across all EPIC probes (P < 0.05 retained).

**Execution**
```
mamba activate tensorqtl_godmc
bash 06f-interaction_trans_candidateSNPs.sh [1-meth_chunks] # ${meth_chunks} is in config file, default is 100
```
You can find a template to run 06f at `./submission_scripts_template/godmc_06f_template.sh`

**Verification & Failure Recovery**
```
cd results/06/logs_f/
grep "successfully" log.txt* | wc -l # should be the same number as log.txt*
# Identify failed jobs
find . -type f -exec grep -L "successfully" {} + # log file shows up means they are failed

# Resubmit failed job (Example: if log.txt_chunk5 appears, resubmit chunk 5)
sbatch 06f-interaction_trans_candidateSNPs.sh 5 
```

### 06g-interaction_trans_candidateCpGs.sh
Follow-up trans-interaction analysis on 2,278 CpGs across genome-wide pruned SNPs (P < 0.05 retained).

**Execution**
```
mamba activate tensorqtl_godmc
bash 06g-interaction_trans_candidateCpGs.sh [1-22] [1-${prune_sub}] # prune_sub was set in ./config file
``` 
You can find a template to run 06g at `./submission_scripts_template/godmc_06g_template.sh`

**Verification & Failure Recovery**
Please check 
```
cd results/06/logs_g/
grep "successfully" log.txt* | wc -l # should be the same number as log.txt*
# Identify failed jobs
find . -type f -exec grep -L "successfully" {} + # log file shows up means they are failed

# Resubmit failed job (Example: if log.txt_chr9_chunk1 appears, resubmit chr9 chunk1)
sbatch 06g-interaction_trans_candidateCpGs.sh 9 1
```

### Check, compress, and upload results
**Execution**
```
bash check_upload.sh 06 check # check module 06 status
bash 06h-compress_data.sh # compress 06 outputs
bash check_upload.sh 06 upload # upload results
```

The output will be automatically uploaded to Bristol SFTP server. 
Thanks for your contribution and time!