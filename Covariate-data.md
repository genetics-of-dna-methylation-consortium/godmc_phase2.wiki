## Covariates
Your covariates file should be a text file (white space separated) with `IID` in the first column followed by headed columns for covariates. You need to specify whether your covariate is a categorical (`factor`) or continuous (`numeric`) variable. For example: `{Name}_factor` or `{Name}_numeric`.  The following covariates are **required**:

- `Sex_factor`: A column of `M`'s for males and `F`'s for females
- `Age_numeric`: In years (can be integer or with decimals)

The following covariates are strongly recommended (but not necessary):

- `Slide_factor`: The slide ID for the methylation array
- Any other important batches

The pipeline will create genetic and methylation principal components for you so you don’t need to add PCs to this file. Please note that you shouldn't add combat or PC variables as covariates as these will capture genetic and/or phenotypic variation of interest. An example of what your file should look like is below:

    IID Sex_factor Age_numeric Slide_factor
    id1 F 30 12345678
    id2 M 42 12345678
    id3 M 76 87654321

Please ensure there are no missing values in the `Sex` and `Age` columns, even if your data is all the same age or all the same sex. Please also ensure that the capitalisation of column headers in the example above is followed.

## Cell counts

We use cell counts as covariates in the methQTL analysis, interaction terms in the cell type interacting meQTL analysis and as phenotypes in the GWA analysis. If you have directly measured cell counts, then we will use these measured cell counts to compare against predicted cell counts.

### Cell counts to use as covariates or interaction terms.

We will estimate 12 cell counts on the normalized betas using `EPIDISH` using Salas et al. prediction in the pipeline so you don't need to provide these.

### Cell counts as GWA phenotypes

The GWA on cell counts will be done on Salas predicted cell counts. The pipeline will generate this for you. 

### Directly measured cell counts

If you are providing your directly measured cell count estimates, please make sure you use the same format as the phenotypes and covariate files and save it as a separate file. Your header should be the same as in the example below. 

```
IID Bcells Tcells Eos Mono Neu Baso
id1 0.01737535 0.0000000 -3.255819e-19 0.06323692 0.8449611 0.09284286
id2 0.07131901 0.0532302 0.000000e+00 0.05687753 0.7669148 0.07237679
id3 0.16438292 0.1637806 -1.042249e-19 0.11164848 0.3932823 0.25849168
```

### Phenotype data for PRS

Please note that phenotype information is not required to run any of the PRS analyses, although if available it can help to validate the polygenic risk scores generated in your sample.

If you have phenotype information for any of the traits for which PRS will be generated, please create a file per trait coding the phenotype variables so that higher values of the variables correspond to higher values (or higher risk in the case of a disease/disorder) of the trait studied.

For each of these files please follow the same formatting guidelines as for the covariate data: white space separated, with `IID` in the first column followed by headed columns for the phenotypes specifying whether your variable is categorical (`factor`) or continuous (`numeric`): `{Name}_factor` or `{Name}_numeric`. 
