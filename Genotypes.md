
* **Input** 
  - [../source/Genotype/Hybrids_G2F_Genotype_Data_All_Years.vcf.zip]

* **Output**
  - output/GENO.csv 
  - output/MAP.csv 

* **Code**
  - [code/1_SNP_filter_codify.sub](https://github.com/QuantGen/MAIZE-HUB/blob/main/pipeline_ecov/2_genotypes/code/1_SNP_filter_codify.sub)
  - [code/2_LD_prune_genotypes.R](https://github.com/QuantGen/MAIZE-HUB/blob/main/pipeline_ecov/2_genotypes/code/2_LD_prune_genotypes.R)

<br>

Running the code in the terminal
```
cd pipeline_ecov/1_phenotypes/code
sbatch 1_get_phenotype.R
```