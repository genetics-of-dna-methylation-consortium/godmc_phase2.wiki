# MODULE STATUS

**Developer:** Xiaopu Zhang

**Scripts status:** Ready

**Prerequisite scripts:** _scripts 00, 01, 02a-02b, 03a-03g, 04_

**Data upload method:** automated upload to sftp to Bristol

## Background
Gene-gene (GxG) and gene-environment (GxE) interactions lead to the increase of DNA methylation variance. A comprehensive search of genome-wide GxG or GxE interaction effects is impractical. Detecting genetic effects associated with DNA methylation variance (variance meQTL or vmeQTLs) is an alternative and efficient way to filter out candidate SNPs, which are likely to be involved in GxG or GxE interactions. See [Yang et al (2012)](https://www.nature.com/articles/nature11401).

## Strategy
**vmeQTL detection will be a two-phase analysis, with a focus on EPIC methylation data. Cohorts participated in vmeQTL analysis should be involved in both phases**.

In phase 1, we will use [BF(Levene's test with median value)](https://en.wikipedia.org/wiki/Brown%E2%80%93Forsythe_test), [DRM](https://eur03.safelinks.protection.outlook.com/?url=https%3A%2F%2Fgithub.com%2Fdrewmard%2FDRM&data=05%7C01%7Cxiaopu.1.zhang%40kcl.ac.uk%7C3ef85e0abbc64236bbac08da9cadc98e%7C8370cf1416f34c16b83c724071654356%7C0%7C0%7C637994567468218223%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C3000%7C%7C%7C&sdata=7XO3UZ9c7nEdDip%2FHc22%2B45qdMfpjxbQjg8vIxUmWtM%3D&reserved=0) and [SVLM](https://eur03.safelinks.protection.outlook.com/?url=https%3A%2F%2Fbmcgenomdata.biomedcentral.com%2Farticles%2F10.1186%2F1471-2156-13-4&data=05%7C01%7Cxiaopu.1.zhang%40kcl.ac.uk%7Cbd04993826454f90411508dad943b412%7C8370cf1416f34c16b83c724071654356%7C0%7C0%7C638061182047507441%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C3000%7C%7C%7C&sdata=ZqBPv3C6W%2BJWy6rlArz1tgWcmnQp4ulowcwopviRlKI%3D&reserved=0) tests to detect vmeQTLs. These methods were selected from performance comparison on simulated data (see [Zhang & Bell (2024)](https://academic.oup.com/g3journal/advance-article/doi/10.1093/g3journal/jkae022/7593033)). The current GoDMC pipeline only releases the code for the first phase. 

In phase 2, we will send a list of SNP-CpG pairs and scripts to each cohort (scripts are in development).

1/ Cohorts will report the linkage disequilibrium between meQTLs (observed from 04 scripts) and vmeQTLs of each candidate CpGs (mandatory). 

2/ Depending on the modifiers information each cohort has (eg. age, sex, cell type, ...), cohort will conduct interaction analysis (optional).

## Analysis
We will use a new version of ([OSCA](https://yanglab.westlake.edu.cn/software/osca/#Overview)) for this analysis.

## Description on vmeQTL scripts

### 07a-vmeQTL_data_preparation.sh

The first script converts genetic data and DNA methylation data to OSCA input. Genetic data tabfiles (`${home_directory}/processed_data/genetic_data/tabfile/data.tab.[1-100]`) are converted to plink format: (`.bed`, `.fam`, `.bim`). DNA methylation data are divided into 22 chromosomes and then converted to OSCA format (`.bod`, `.opi`, `.oii`) here: `${home_directory}/processed_data/methylation_data/vmeQTL/meth_vmeQTL_input.chr[1-22]`. The CpG annotations are updated by OSCA.

How to run script 07a:

```
bash 07a-vmeQTL_data_preparation.sh
```

Note:
- The option `–methylation-m` in script 07a does not mean that the DNA methylation data are M values. We use this option because the `–methylation-beta` option requires input methylation data ranging from 0 to 1, otherwise it reports errors. The adjusted DNA methylation data from the pipeline does not meet this requirement, so we use the `–methylation-m` option instead.
- The provided annotation files `{home_directory}/resources/methylation/vmeQTL/EPIC_annotation_autochr.opi` include CpG annotations from EPIC array version1 and version2. 

After running 07a, please check if you have plink format genetic data tabfiles here:

```
ls ${home_directory}/processed_data/genetic_data/tabfile/data.tab.[1-100].bed
ls ${home_directory}/processed_data/genetic_data/tabfile/data.tab.[1-100].bim
ls ${home_directory}/processed_data/genetic_data/tabfile/data.tab.[1-100].fam

Please check your data has been converted to OSCA format:

```
ls ${home_directory}/processed_data/methylation_data/vmeQTL/meth_vmeQTL_input.chr*.bod
ls ${home_directory}/processed_data/methylation_data/vmeQTL/meth_vmeQTL_input.chr*.opi
ls ${home_directory}/processed_data/methylation_data/vmeQTL/meth_vmeQTL_input.chr*.oii
```


### 07b-run_cis_vmeQTL.sh

To save storage and running time, we only identify cis-vmeQTLs. Three variables are required as input to 07b scripts - `$1` is the vQTL methods (BF, SVLM or DRM), `$2` is the chromosome (1-22), and `$3` is the genetic chunk. Because we only run cis-vmeQTL, we submit 07b jobs by each chromosome, i.e. when `$2` is 1, `$3` will be the genetic chunk index which contains SNPs from chromosome 1. 

To do this, user can run example code [here](https://github.com/genetics-of-dna-methylation-consortium/goDMC_phase2/wikiExample-code-to-submit-07b-script). Below are detailed description about the code.

```
for i in $(seq 1 ${genetic_chunks})
do
chr=`cut -f 1 ${tabfile}.tab.$i.bim | sort | uniq`
echo $i $chr >> ${section_07_dir}/tabfile.info
done

count=`awk 'BEGIN{FS=" "}{print NF}' ${section_07_dir}/tabfile.info | sort | uniq`
for i in $count
do
cut -d ' ' -f $i,1 ${section_07_dir}/tabfile.info >> ${section_07_dir}/tabfile.temp
done

awk 'BEGIN{FS=" "}{if($2>0) print}' ${section_07_dir}/tabfile.temp | sort -k1,1n | uniq > ${section_07_dir}/tabfile.info1

rm ${section_07_dir}/tabfile.info
rm ${section_07_dir}/tabfile.temp
```

The first and second column of `${section_07_dir}/tabfile.info1` represent the genetic chunk and which chromosome these SNPs are included. An tabfile.info1 example below shows SNPs in genetic chunk 1-8 are from chr1 and SNPs in genetic chunk 8-9 are from chr2.
```
head ${section_07_dir}/tabfile.info1
1 1
2 1
3 1
4 1
5 1
6 1
7 1
8 1
8 2
9 2
```

Then the 07b script submission can be
```
cat ${section_07_dir}/tabfile.info1 | while read line; 
do 
genetic_chunk=`echo $line | cut -d " " -f 1`
chr=`echo $line | cut -d " " -f 2`
sbatch 07b-run_cis_vmeQTL.sh drm $chr $genetic_chunk
sbatch 07b-run_cis_vmeQTL.sh svlm $chr $genetic_chunk
sbatch 07b-run_cis_vmeQTL.sh BF $chr $genetic_chunk
done
```

Note:
- Running time for each array job is ~1-2 hours with 500 samples.
- The total storage of summary statistics is expected to be <200G per cohort.
- The cis-wind option in 07b script shows difference in OSCA between the BF method (-cis-wind 2000) and SVLM/DRM methods (-cis-wind 2000000). The reason is that SVLM and DRM are recently implemented in OSCA, so -cis-wind represents “bp”. The BF method was implemented in the old version and the -cis-wind represents “kb”. 

### 07c-run_cis_vmeQTL.sh
We used 07c script to check whether all 07b jobs are successful and resubmit the failed jobs.
Please run:
```
bash ./07c-check_vmeQTL_results.sh BF
bash ./07c-check_vmeQTL_results.sh drm
bash ./07c-check_vmeQTL_results.sh svlm
```

Please rerun 07c after all resubmitted jobs are finished to ensure you got output 
```
using BF method to detect vmeQTLs is successful
using drm method to detect vmeQTLs is successful
using svlm method to detect vmeQTLs is successful
```

All required scripts are finished here. Thanks for your efforts!
**`Please upload results/07 to bristol sftp server`**

Any issues related to variance meQTL module, please contact Xiaopu Zhang (xiaopu.1.zhang@kcl.ac.uk).