# MODULE STATUS

**Developers:** Xiaopu Zhang (xiaopu.1.zhang@kcl.ac.uk)

**Scripts status:** Ready. Please upload your results before **Sep 30th, 2026**

**Prerequisite scripts:** 01, 02, 03

**Data upload method:** Automated upload to sftp to Bristol

Please contact Xiaopu Zhang (xiaopu.1.zhang@kcl.ac.uk) if you have any queries.

## Background
Genetic associations may change under certain conditions, for example, there may be sex-specific, age-specific, or cell type-specific effects. We can test this by fitting interactions between age/sex/cell-type and genotype. Given that the genome-wide interaction analysis brings a heavy computational burden, we used the approach to identify vmeQTLs ([Zhang et al., 2026](https://link.springer.com/article/10.1186/s13059-026-03947-w))  to shortlist a candidate list of SNPs and CpGs involved in interaction analysis from [module 07](https://github.com/genetics-of-dna-methylation-consortium/godmc_phase2/wiki/Run-variance-meQTL-analysis).

## Inclusion criteria
Cohorts with **EPIC v1** data are encouraged to participate; prior participation in module 07 (now closed) is **NOT** mandatory.

## Strategy
Meta-analysis of module 07 has generated the list of cis-vmeQTLs and CpGs to carry out interaction analysis for module 06. In addition to that, a list of SNPs and CpGs of interests are included to explore the trans-vmeQTL effects.

Interaction analysis is conducted using a [modified version of tensorQTL](https://github.com/ZXiaopu/tensorqtl_godmc)(the original version of tensorQTL can be found [here](https://github.com/broadinstitute/tensorqtl/tree/master)), on both cis- and trans- vmeQTLs and related CpGs

As a reference for running time, we have recorded how long it took to run each script in a dataset (N=1325, 5.2M SNPs)
<img width="772" height="406" alt="Screenshot 2026-07-22 at 22 42 46" src="https://github.com/user-attachments/assets/db8d4e71-6cfd-46a0-b049-bb1266140ad6" />

For all scripts, you can find submission templates in ./submission_scripts_template/.

## Setup
1/ We have developed an environment of modified tensorqtl for this module, you can find it in `./resources/bin/tensorqtl/` folder. Please create this environment.
```bash
mamba env create -f ./resources/bin/tensorqtl/tensorqtl_env.yml
mamba activate tensorqtl_godmc
```
2/ Add a tab-delimited BMI file “BMI.txt” in input_data, two columns (IID, BMI) as the example below shows. 
```
IID BMI
1 25
2 27.1
...
```
* If only part of the samples with BMI information, fill NA to the missing samples.
* If you do not have BMI information, keep the header and leave it empty, as shown below.
```
IID BMI
```
3/ Add below parameters to ./config
```
BMI="${home_directory}/input_data/BMI.txt"
prune_sub="5"
``` 
* prune_sub=5 works well for cohorts with around 1500 samples. We suggest setting prune_sub=50 for a cohort with more than 7000 samples. Please adjust the prune_sub parameter for your own cohorts.

4/ Fill R_directory in ./config - 06c/06f/06g will report a bug if left empty. To find your R_directory, run ```which R```

5/ Install the R packages below if they were not available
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

### 06a-process_input_data.sh
This script prepares and processes the input data for the whole module 06, including genotype, DNA methylation, and environmental factor data.
Please run the script as 
`bash ./06a-process_input_data.sh`
Please check if you have the following files and also log file
```
ls ./processed_data/genetic_data/tabfile/data.tab.[1-genetic_chunk].bed | wc -l # should be the same number as ${genetic_chunk}
ls ./processed_data/genetic_data/tabfile/data.chr.[1-22].bed | wc -l # should be 22
ls ./processed_data/genetic_data/tabfile/data.prunedSNPs.chr[1-22].chunk[1-prune_sub].bed # should be 22*${prune_sub}
ls ./processed_data/genetic_data/tabfile/data.vQTLs.bed 
ls ./results/06/E_summary.csv
ls ./results/06/E_plots.pdf
grep "successfully" results/06/logs_a/log.txt
```

### 06b-missing_association.sh
Module 07 ran 3 methods (BF, DRM, and SVLM) to identify vmeQTLs using the software OSCA. Due to the implementation of OSCA, 34,137 CpGs were only detected by BF but not by DRM and SVLM. These CpGs will be rerun with DRM and SVLM methods implemented in updated OSCA in this script

Please skip 06b if your cohort has not been included in the module 07 meta-analysis. This script includes a step to check if your cohort is included. If you have any doubts, please contact [Xiaopu](xiaopu.1.zhang@kcl.ac.uk).

Please run it as
`bash 06b-missing_associations.sh [chr]`
These 34k CpGs were not on chromosome 13-15,21-22, so the input [chr] should be the number between 1-12 and 16-20.
You can find a template to run 06b at ./submission_scripts_template/godmc_06b_template.sh

Please check
- No temporary folders called “oscatmp_[digits]_1_1” in ${scripts_directory}. 06b generates these temporary folders, which will be deleted after 06b runs successfully. If they were not deleted, the 06b job might still be running or have failed.
- Check the log file `results/06/logs_b/log.txt` has reported “06b chr[chr] has been done successfully at [time]”

### 06c-interaction_cis.sh
This script runs GxE interaction analysis on candidate SNPs and CpGs from module 07 meta-analysis results (~128K CpGs). It conducts the interaction analysis with age, sex, age*sex, age^2, age^2*sex, smoking, BMI, cell component, and genetic PCs. Except for BMI, all other factors were already generated in module 03.

Only P<5e-8 G-genetic PC results will be saved while P=1 is the threshold for interaction analysis with other Es. We hypothesised that vmeQTLs interacting with genetic PCs might represent genetic variants interacting with genetic contexts, which could refer to epistasis. However, it’s impossible to run meta-analysis on G-genetic PC interactions; therefore, follow-up analysis will only focus on vmeQTLs and CpGs repeatedly detected to significantly interact with genetic PCs in multiple cohorts.

06c needs to use the tensorqtl_godmc environment. Please activate the environment before running 06c. 
```
mamba activate tensorqtl_godmc
```

Because this script performs cis-analysis only, we will submit jobs by chromosome, ensuring that the input genotype and DNA methylation data are on the same chromosome for each job to save time. To do that, please use or modify `./submission_scripts_template/godmc_06c_template.sh`

After running 06c, please check –
```
cd results/06/logs_c
grep "successfully" log.txt*
```

- To find out which log file does not print “successfully” run `find . -type f -exec grep -L "successfully" {} +` and resubmit the failed jobs by running 
`sbatch 06c-interaction_cis.sh $genetic_chunk $chr`
eg. if you see log.txt_genetic9_chr2 is failed, resubmit `sbatch 06c.interaction_cis.sh 9 2`

### 06d.vmeQTL_detection_candidateSNPs.sh
We have collected the summary statistics from 14 previous variance QTL analyses, observing 1,375 vQTLs. 06d runs the vmeQTL detection on the 1,375 genetic variants against all EPIC probes. vmeQTL detection used BF, DRM, and SVLM methods, implemented in OSCA.
Please run 06d as
```
bash 06d-vmeQTL_detection_candidateSNPs.sh BF [chr]
bash 06d-vmeQTL_detection_candidateSNPs.sh drm [chr]
bash 06d-vmeQTL_detection_candidateSNPs.sh svlm [chr]
```
You can find a template to run 06d at `./submission_scripts_template/ godmc_06d_template.sh`
Please check 
```
cd results/06/logs_d
grep "successfully" log.txt*
```
- To find out which log file does not print “successfully”, run `find . -type f -exec grep -L "successfully" {} +` and resubmit the failed jobs by running 
`sbatch 06d-vmeQTL_detection_candidateSNPs.sh $method $chr`
eg. if ./log.txt_methodsvlm_chr19 file shows the array job failed, resubmit by running `sbatch 06d-vmeQTL_detection_candidateSNPs.sh svlm 19`

### 06e-vmeQTL_detection_candidateCpGs.sh
06e runs the vmeQTL detection on the 2,278 CpGs against genome-wide pruned SNPs using BF, DRM, and SVLM methods
Please run 06e as
```
bash 06e-vmeQTL_detection_candidateCpGs.sh BF [chr]
bash 06e-vmeQTL_detection_candidateCpGs.sh drm [chr]
bash 06e-vmeQTL_detection_candidateCpGs.sh svlm [chr]
```
You can find a template to run 06e at `./submission_scripts_template/godmc_06e_template.sh`
Please check 
```
cd results/06/logs_e
grep "successfully" log.txt*
```
To find out which log file does not print "successfully", run `find . -type f -exec grep -L "successfully" {} + `, and resubmit the failed jobs by running `sbatch 06e-vmeQTL_detection_candidateCpGs.sh ${method} ${chr}`
eg if ./log.txt_methodsvlm_chr19 file shows the array job failed, resubmit by running `sbatch 06e-vmeQTL_detection_candidateCpGs.sh svlm 19`

The BF method on chromosomes 1-6 may take more than 24 hours to run for cohorts using the HRC imputation panel and with sample sizes>1000. If there is a limitation on running time on HPC or you want to run 06e faster, we provided [alternative approach to customize 06e submission](https://github.com/genetics-of-dna-methylation-consortium/godmc_phase2/wiki/Run-06e-in-chunks) 
 
### 06f-interaction_trans_candidateSNPs.sh
As a follow-up analysis of 06d, this script runs the interaction analysis on the 1,375 vQTLs and all EPIC probes. The involved environmental factors are age, sex, age*sex, age^2, age^2*sex, smoking, BMI, and cell component. Interaction analysis results surpassing P<0.05 are retained.

06f needs to use the tensorqtl_godmc environment. Please activate the environment before running 06f. 
```
mamba activate tensorqtl_godmc
bash 06f-interaction_trans_candidateSNPs.sh [1-meth_chunks] # ${meth_chunks} is in config file, default is 100
```
You can find a template to run 06f at `./submission_scripts_template/godmc_06f_template.sh`

After running 06f, please check –
```
cd results/06/logs_f/
grep "successfully" log.txt*
```
To find out which log file does not print “successfully”, run `find . -type f -exec grep -L "successfully" {} +`, and resubmit the failed jobs by running `sbatch 06f-interaction_trans_candidateSNPs.sh $chunk`

### 06g-interaction_trans_candidateCpGs.sh
As a follow-up analysis of 06g, this script runs the interaction analysis on the 2,278 CpGs and genome-wide pruned SNPs. The involved environmental factors are age, sex, age*sex, age^2, age^2*sex, smoking, BMI, and cell component. Interaction analysis results surpassing P<0.05 are retained.

06g needs to use the tensorqtl_godmc environment. Please activate the environment before running 06g. 
```
mamba activate tensorqtl_godmc
bash 06g-interaction_trans_candidateCpGs.sh [1-22] [1-${prune_sub}] # prune_sub was set in ./config file
``` 
You can find a template to run 06g at `./submission_scripts_template/godmc_06g_template.sh`

Please check 
```
cd results/06/logs_g/
grep "successfully" log.txt*
```
To find out which log file does not print “successfully”, run `find . -type f -exec grep -L "successfully" {} +`, and resubmit the failed jobs by running `sbatch 06g-interaction_trans_candidateCpGs.sh $chr $chunk`
