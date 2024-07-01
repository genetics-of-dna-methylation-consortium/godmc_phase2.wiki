# MODULE STATUS

**Developers: Xiaopu Zhang and Olivia Castellini **

**Scripts status:** In development 

**Prerequisite scripts:** _(list those that need to be run first)_

**Data upload method:**

### Background
Genetic associations may change under certain conditions, for example there may be sex-specific, age-specific, or cell type-specific effects. We can test this by fitting interactions between age/sex/cell-type and genotype. For age and sex this is straightforward, and can be easily adapted to cell counts also. For example, with proportion estimates for 12 different cell types, measuring the interaction term between genotype and each cell-type estimate will capture whether a genotypic effect is specific to a particular cell type. E.g:

DNAm ~ genotype + covs + Neu + Neu*genotype
