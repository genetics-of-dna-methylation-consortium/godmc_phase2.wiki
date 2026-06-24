# MODULE STATUS

**Developers:** Xiaopu Zhang (xiaopu.1.zhang@kcl.ac.uk)

**Scripts status:** In development, scripts are expected to be released in **July 2026**

**Prerequisite scripts:** 01, 02, 03

**Data upload method:** Automated upload to sftp to Bristol

Please contact Xiaopu Zhang (xiaopu.1.zhang@kcl.ac.uk) if you have any queries.

## Background
Genetic associations may change under certain conditions, for example, there may be sex-specific, age-specific, or cell type-specific effects. We can test this by fitting interactions between age/sex/cell-type and genotype. Given that the genome-wide interaction analysis brings a heavy computational burden, we focused on a candidate list of genetic variants and CpGs detected from module 07.

## Inclusion criteria
Cohorts with **EPIC v1** data are encouraged to participate; prior participation in Module 07 (now closed) is **NOT** mandatory.

## Strategy
Module 07 applied the vmeQTL approach ([Zhang et al., 2026](https://link.springer.com/article/10.1186/s13059-026-03947-w)) to identify genetic variants and CpGs which might be involved in gene-environment interactions. Meta-analysis of module 07 has generated the list to carry out interaction analysis for module 06.

Interaction analysis will be conducted using a [modified version of tensorQTL](https://github.com/ZXiaopu/tensorqtl_godmc)(the original version of tensorQTL can be found [here](https://github.com/broadinstitute/tensorqtl/tree/master)).

### 06a-prepare_phase2_requirements.sh
This script checks if all required data are ready and converted genotype and DNA methylation data to the required formats.

### 06b-missing_association.sh
This script is **ONLY** required to run by cohorts participated into module 07.
Module 07 ran 3 methods (BF, DRM, and SVLM) to identify vmeQTLs using the software OSCA. Due to the implementation of OSCA, 34,137 CpGs were only detected by BF but not by DRM and SVLM. These CpGs will be rerun in this script

### 06c-GEinteraction.sh
This script runs GE interaction analysis with both CPU and GPU options.

