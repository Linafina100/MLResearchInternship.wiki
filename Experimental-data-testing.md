# Experimental data testing
## Introduction
To determine the real-world applicability of the simulation-trained workflow, the machine learning pipeline was validated against experimental battery data.

## Test 1 (LINA)

### Retrieving data
Due to the lack of large datasets containing both LFP and NMC batteries, two independent datasets were combined to better represent a real world scenario. The LFP data were obtained from a study published in 2024 (Pérez Vega-Leal, A., Perales Esteve, M. Á., & Martínez Heredia, J. M., Experimental dataset of charge and discharge tests of a LiFePO4 rechargeable battery). The dataset contains measurements from a single real LFP cell (LiFePO4 32700, 6000 mAh) over 579 discharge cycles. Each cycle consists of a rest period, a 6 A discharge to a 2.5 V cutoff, and a second rest period, with approximately 1 Hz sampling.

This dataset was combined with data from Zhu et al. (Nature Communications, 2022), which contains measurements from three real NMC cells tested at different temperatures (CY25-05_1 #1, CY35-05_1-#1, and CY45-05_1-#1), with a total of 1,782 discharge cycles

### Feature Engineering
The scripts `parse_real_lfp.py` and `parse_real_nmc.py` reshape the two datasets into the (`Time [s]`, `Voltage [V]`, `Capacity [A.h]`, `Chemistry`, `Variation_ID`) format expected by `experiments/03_continuous_discharge_soc_sweep/feature_engineering_continuous.py`. For the LFP data, capacity was calculated by integrating the discharge current, while for the NMC data it was taken directly from the per cycle `Q discharge/mA.h` column, which was confirmed to reset to 0 at the start of each cycle. The `ml_pipeline.py` script was left unchanged and applied a standard train/test split to the combined dataset. After feature extraction, 2,359 real battery cycles remained: 577 LFP and 1,782 NMC.

### Results

| Model | Accuracy |
|---|---|
| Random Forest | 100.00% |
| XGBoost | 100.00% |

Because the perfect accuracy was suspicious and could indicate that the model was simply distinguishing between the different test devices rather than the battery chemistries, an additional test was performed. The three NMC cells were relabeled according to their device identity (CY25, CY35, and CY45) instead of their chemistry. The same feature extraction and training pipeline was then run without any other changes.

| Task | Accuracy |
|---|---|
| LFP vs. NMC (chemistry) | 100.00% |
| NMC cell A vs. B vs. C (same chemistry, different physical devices) | **100.00%** |

The pipeline distinguished between the three NMC cells with the same accuracy as when distinguishing between LFP and NMC. This suggests that the model is not learning battery chemistry alone, but is instead picking up features that distinguish the individual test devices. Since chemistry is confounded with device identity in this dataset, the perfect classification accuracy cannot be interpreted as evidence of reliable chemistry classification.

### Why the confounding is so severe

There are several reasons why the results could be affected by the differences between the test devices rather than by battery chemistry.

* **Small and unbalanced dataset:** The dataset contains only one physical LFP cell and three physical NMC cells. All LFP measurements therefore come from the same cell and the same testing setup. Since there is no second LFP cell, it is impossible to tell whether the model has learned features that are specific to LFP chemistry or simply features specific to that one cell.

* **Train/test split does not separate devices:** The split prevents the same cycle from appearing in both the training and test sets, but cycles from the same physical cell can still appear in both. Since each cell has many cycles, the model can learn characteristics that are specific to each device.

* **Different measurement setups:** The LFP and NMC data were collected using different equipment and protocols. The LFP data were sampled at 1 Hz using a fixed 6 A discharge and 2.5 V cutoff, while the NMC data used a different sampling method and were tested at 25, 35, and 45°C. These differences can create patterns that allow the model to separate the datasets without actually learning battery chemistry.

The NMC control test supports this explanation, since the model was able to distinguish between the three NMC cells even though they all have the same chemistry.

### Conclusion

This experiment does not provide evidence that the voltage bin dV/dQ approach can reliably classify real LFP and NMC cells. The results instead can be driven by differences between the test setups, such as equipment, protocols, or sampling methods.

A stronger evaluation would require:

1. **Multiple physical cells per chemistry**, rather than one LFP cell and three NMC cells.
2. **The same lab, equipment, and test protocol** for both chemistries, with chemistry as the main difference.
3. **Splitting the data by physical cell**, so that all cycles from one cell are kept entirely in either the training or test set. This prevents the model from learning device specific patterns.

Until data meeting these conditions are available, this real world dataset cannot reliably validate the classification approach.

## Test 2: CALCE experimental data

### Retrieving data
To test the simulated training data pipeline on experimental data the folder experimental/09_calce_data_integration was created. Experimental data was downloaded from https://calce.umd.edu/battery-data. INR 18650-20R data for cell chemistry LiNiMnCo/Graphite (Sample 1 and 2 at 25 degrees celcius) and A123 Battery data (low-current OCV file for 25 degrees celcius) for cell chemistry LiFePO4 was downloaded. 


### Pipeline workflow
overall pipeline workflow  - graph thing to see how fiels contribute to ml_pipeline_calce.py?


#### 1. Build merged experimental dataset (build_calce_dataset.py)
The main purpose of this script is to turn raw CALCE experimental battery data into a single, standardised dataset that can be used in an machine learning pipeline. The script consists of two main stages: firstly processing of each raw CALCE file individually and secondly merging of all processed files into one merged .csv file. 

* The function parse_calce_discharge_file handles one battery file at time. Variating column names are mapped to project-standard names, making the output compatible with the feature engineering pipeline. Units are also standardized. Discharge segments are filtered out based on current or voltage trends. Capacity and SOH are computed if not already known (SOH values are also clamped into an interval of [0.5, 0.1]). Metadata columns are also standardized. 

* The function merge_calce_dataset collects all CALCE files into a merged dataset. The script uses file names as a proxy for battery type to add a lable to the raw data. The folder is searched through recursively for files matching the filename pattern. Files of valid file types are filtered and parse_calce_discharge_file is called for each match. All traces are concatenated into one large table. The output is saved in a .csv file. 


#### 2. Feature engineering (feature_engineering_calce.py)
The file feature_engineering_calce.py, based on the workflow of feature_engineering_const_random.py, turns raw time-series into a single feature table. The feature table has one row per battery and uses voltage-binned dV/dQ features. 

* The main function create_features_by_voltage_bins uses the CALCE dataset as input to create the voltage-binned features. One battery ID is created from each battery trace and voltage bin boundaries are defined. The script creates bins from 1.8 V to 4.3 V in increments of 0.1 V. This results in bin names such as dV_dQ_2.0_1.9. The script then loops over each battery, ensuring the discharge is processed in time order and missing capacities are replaced. Voltage and capacity differences are computed to form dV/dQ ratios. Non-feature metadata is collected for each battery. Then, dV/dQ are computed and binned by voltage. For each voltage bin, all dV/dQ are averaged as scalars are ideal as machine learning input. Voltage bins absent of batteries are removed to shrink the feature table. The output is saved in a .csv file. 

Some of the differences between the scripts feature_engineering_calce.py and feature_engineering_const_random.py are:
* Noise filtering and smoothing: the script for experimental data calculates voltage and capacity differences directly, meanwhile the script for synthetic data implements a Savitzky-Golay filter to smooth out simulation noise while preserving main peaks slopes before calculating derivatives. This prevents division-by-zero. 
* Battery ID assignment: for experimental data, the battery ID is assigned directly from the variation_ID column. For synthetic data, a unique numeric battery ID is generated by grouping across multiple simulation parameters (chemistry, size multiplier, SOH etc.)


#### 3. ML pipeline (ml_pipeline_calce.py)

Since the goal of this pipeline is to train the classifier on synthetic data and then evaluate on experimental data, synthetic data must be generated before classification. This is done by running the files simulate_batteries.py and feature_engineering_simulated.py located in experiments/09_calce_data_integration. These files are copies of the original simulate_batteries.py and feature_engineering.py except for one modification in feature engineering. This script does not contain the code block implementing the mutual average coverage rule (explanined in Handling missing data (NaNs)), since this leads to a very low number of features being used for classification decisions. The mutual average coverage rule was added to prevent data leakage for when predicting on training data only. When using experimental test set, this data is completely new to the model. However, to remove NaNs, SimpleImputers are used to replace NaNs with numerical median values (double check with gemini that this is true)

Then, the script ml_pipeline_calce.py can be run. 


### Results
from build_calce_dataset.py : 4 experimental batteries
from feature engi (?)
- ml pipeline clace output graph after commenting out nan block
- accuracy before and after commenting out nan block

### Limitaitons
- only 4 batteries experimetna datapoints. too little to draw larger conclusions 