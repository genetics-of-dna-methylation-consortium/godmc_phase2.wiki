### **Q1. What does prune_sub do?**
prune_sub is used in 06e and 06g to save running time and computational resources in large cohorts. Prune_sub refers to the chunks of genotype data for each chromosome. For example, if prune_sub = 5, genotype data of each chromosome are split into 5 chunks.

The number of prune_sub affects the job numbers of 06e and 06g. The total number of 06e for BF method is 22*prune_sub if you choose to run 06e-vmeQTL_detection_candidateCpGs_largeCohort.sh. The total number of 06g is 22*prune_sub.

A large prune_sub leads to more job to run. However, a small prune_sub requires more memory and runs longer for 06e/06g.

Suggestions for setting prune_sub. N(samples) ~ 1500, set prune_sub=5. N (samples) > 7000, set prune_sub=50

***


### **Q2. Error in `06c`: "vmeQTL list 1 is not updated; please redownload it"**

**Cause**: An updated version of vmeQTL_list1.txt was released.

**Solution**: Redownload list 1, update your local resources directory, and re-process the DNA methylation data before re-running `06c`:

```
sftp -P 2222 -oIdentityFile=$key ${sftp_username}@${sftp_address}:/sftp/vmeQTL_resources <<EOF
get vmeQTL_list1.txt
EOF
mv vmeQTL_list1.txt ${scripts_directory}/resources/methylation/vmeQTL

${R_directory}Rscript ${scripts_directory}/resources/methylation/vmeQTL_process_tabfile_phase2_cisCpGs.R \
    ${untransformed_methylation_adjusted_pcs}.RData \
    ${meth_vmeQTL_directory}/vmeQTL_phase2/adjustcovs_cpg_phase2_cisCpGs_chr \
    ${vmeQTL_list1} \
    TRUE
```
***

## **Q3. Which 06e script should I run?**
Two script choices are depending on cohort size, statistical method, and HPC limits:
* Standard (06e-vmeQTL_detection_candidateCpGs.sh): Processes 1 job per chromosome (22 jobs total per method).
* Large Cohort (06e-vmeQTL_detection_candidateCpGs_largeCohort.sh): Splits each chromosome into prune_sub chunks to parallelize execution (e.g., if prune_sub=5, total jobs = 22 x 5 = 110).

DRM & SVLM methods: Fast algorithms. Use Standard for almost all cohorts.

BF method: Computationally intensive.
* Use large cohort (chunked) if: N>1,400 and using an HRC imputation panel, OR cluster walltime limits are strict.
* Use Standard otherwise.

**Benchmark Examples**

Example1. Cohort 1 (N=1,325, 1KG panel, free cluster resources)
* Running 06e-vmeQTL_detection_candidateCpGs.sh for BF, DRM, and SVLM methods. 
* 22 jobs per method.
* DRM/SVLM: 5-40min per job, BF: 2-7hours per job, depending on the chromosome.


Example2. Cohort 2 (N=7,261, HRC panel, free cluster resources)
* Running 06e-vmeQTL_detection_candidateCpGs_largeCohort.sh for BF (prune_sub=50)
* Running 06e-vmeQTL_detection_candidateCpGs.sh for DRM and SVLM
* BF: 22*50=1100 jobs. DRM and SVLM: 22 jobs per method.
* BF: 30min-2.5hours per job. DRM/SVLM: 10min-2hours per job.

***
## **Q4. Can I adapt module 06 scripts into array jobs?** ##
***
Yes. Script templates provided in the `submission_scripts_template/` folder are formatted for straightforward conversion into SLURM or SGE job arrays.





_If you encounter further issues, please submit an issue on GitHub or contact [Xiaopu](xiaopu.1.zhang@kcl.ac.uk)_