
* **Input** 
  - [1_phenotypes/output/PHENO.csv]()

* **Output**
  - output/year_location_info.csv

* **Code**
  - [code/1_SNP_filter_codify.sub](https://github.com/QuantGen/MAIZE-HUB/blob/main/pipeline_ecov/2_genotypes/code/1_SNP_filter_codify.sub)
  - [code/2_LD_prune_genotypes.R](https://github.com/QuantGen/MAIZE-HUB/blob/main/pipeline_ecov/2_genotypes/code/2_LD_prune_genotypes.R)

<br>

Running the code in the terminal
```
cd pipeline_ecov/2_genotypes/code
sbatch 1_SNP_filter_codify.sub
sbatch 2_LD_prune_genotypes.R
```