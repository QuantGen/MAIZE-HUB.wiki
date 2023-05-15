* **Input** 
  - [3_year_location_summary/output/year_location_info.csv]()
  - [4_weather/output/[year-location name].met]

* **Output**
  - output/[year-location name].csv

* **Code**
  - [code/1_apsim_sim.R](https://github.com/QuantGen/MAIZE-HUB/blob/main/pipeline_ecov/5_APSIM/code/1_apsim_sim.R)
  - [code/1_apsim_sim.sub](https://github.com/QuantGen/MAIZE-HUB/blob/main/pipeline_ecov/5_APSIM/code/1_apsim_sim.sub)

<br>

Running the code in the terminal
```
cd pipeline_ecov/5_APSIM/code
sbatch 1_apsim_sim.sub
```
<br>

<- [Back](https://github.com/QuantGen/MAIZE-HUB/wiki/Pipeline-data-curation)