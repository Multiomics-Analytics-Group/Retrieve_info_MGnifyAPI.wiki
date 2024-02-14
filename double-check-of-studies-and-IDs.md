# Variables considered and first outcomes numbers

- experiment types = ('metagenomics', 'metatrascriptomics', 'assembly')
- choose the highest pipeline version for run_id

## Marco

**Missing values per variable**

Are there any missing data in the dataframe? no

**Number of samples per biome (median)**

                                              biomes  n_samples

0                         root:Engineered:Wastewater       81.0

1        root:Engineered:Wastewater:Activated Sludge       12.0

2  root:Engineered:Wastewater:Activated Sludge, r...       70.0

3   root:Engineered:Wastewater:Industrial wastewater       30.0

4  root:Engineered:Wastewater:Industrial wastewat...        1.0

5  root:Engineered:Wastewater:Industrial wastewat...       14.0

6  root:Engineered:Wastewater:Nutrient removal:Bi...        6.0

7  root:Engineered:Wastewater:Nutrient removal:Di...        6.0

8  root:Engineered:Wastewater:Nutrient removal:Ni...        1.0

9        root:Engineered:Wastewater:Water and sludge      179.0


**Value counts experiment_type:**

experiment_type

metagenomic           985

assembly              530

metatranscriptomic     99

Name: count, dtype: int64

**Value counts biomes**

root:Engineered:Wastewater:Water and sludge                                                      708

root:Engineered:Wastewater                                                                       497

root:Engineered:Wastewater:Activated Sludge                                                      225

root:Engineered:Wastewater:Activated Sludge, root:Engineered:Wastewater:Industrial wastewater     70

root:Engineered:Wastewater:Industrial wastewater                                                  67

root:Engineered:Wastewater:Industrial wastewater:Petrochemical                                    24

root:Engineered:Wastewater:Nutrient removal:Dissolved organics (anaerobic)                        12

root:Engineered:Wastewater:Nutrient removal:Biological phosphorus removal:Activated sludge         8

root:Engineered:Wastewater:Industrial wastewater:Agricultural wastewater                           2

root:Engineered:Wastewater:Nutrient removal:Nitrogen removal                                       1

Name: count, dtype: int64


## Sebastian
1. number of samples >= ***
2. tot number of studies considered => ***
3. tot number of samples considered => ***