# Experimental data testing
## Introduction
To determine the real-world applicability of the simulation-trained workflow, the machine learning pipeline was validated against experimental battery data.

## Test 1 (LINA)

### Retrieving data: 
Due to the lack of large datasets containing both LFP and NMC batteries, two independent datasets were combined to evaluate the model on real battery data. The LFP data were obtained from a study published in 2024 (Pérez Vega-Leal, A., Perales Esteve, M. Á., &amp; Martínez Heredia, J. M., <em>Experimental dataset of charge and discharge tests of a LiFePO4 rechargeable battery</em>). The dataset contains measurements from a single real LFP cell (LiFePO4 32700, 6000 mAh) over 579 discharge cycles. Each cycle consists of a rest period, a 6 A discharge to a 2.5 V cutoff, and a second rest period, with approximately 1 Hz sampling.</p><p>This dataset was combined with data from Zhu et al. (<em>Nature Communications</em>, 2022), which contains measurements from three real NMC cells tested at different temperatures (CY25-05_1 #1, CY35-05_1-#1, and CY45-05_1-#1), with a total of 1,782 discharge cycles.

### Feature Engineering
The scripts <code inline="">parse_real_lfp.py</code> and <code inline="">parse_real_nmc.py</code> reshape the two datasets into the (<code inline="">Time [s]</code>, <code inline="">Voltage [V]</code>, <code inline="">Capacity [A.h]</code>, <code inline="">Chemistry</code>, <code inline="">Variation_ID</code>) format expected by <code inline="">experiments/03_continuous_discharge_soc_sweep/feature_engineering_continuous.py</code>. For the LFP data, capacity was calculated by integrating the discharge current, while for the NMC data it was taken directly from the per cycle <code inline="">Q discharge/mA.h</code> column, which was confirmed to reset to 0 at the start of each cycle.

#### Original real data test
The original version of this experiment combined the two real datasets and used a standard train/test split. This resulted in 100% accuracy for both Random Forest and XGBoost. However, this test was not suitable for evaluating generalization because cycles from the same physical cells could appear in both the training and test sets.</p><p>A control test was therefore performed by relabeling the three NMC cells according to their device identity (CY25, CY35, and CY45) instead of their chemistry. The same pipeline again achieved 100% accuracy when distinguishing between the three NMC cells.</p><p>This showed that the model could distinguish between physical devices, even when they had the same chemistry. The perfect LFP vs. NMC accuracy could therefore not be interpreted as reliable chemistry classification.</p><p>Because the original script did not perform the intended sim to real evaluation, these results are discarded and are not used as evidence for model performance.

####Corrected sim to real evaluation
The corrected experiment instead evaluates whether a model trained on simulated data can classify real battery data.</p><p>The four simulated datasets from experiment 03 were combined to cover a wider voltage range. The synthetic and real data were then combined before feature extraction so that both datasets used exactly the same feature columns. After feature extraction, the data were separated again.</p><p>The model was trained on <strong>100% of the synthetic data</strong> and tested on <strong>100% of the real data</strong>. No real data was used during training.</p><p>The final dataset contained:</p><ul><li><p><strong>Training:</strong> 996 synthetic LFP and 943 synthetic NMC batteries</p></li><li><p><strong>Testing:</strong> 577 real LFP and 1,782 real NMC cycles</p></li><li><p><strong>Features:</strong> 10 voltage bins from <code inline="">3.4–3.3 V</code> to <code inline="">2.5–2.4 V</code></p></li></ul>

### Results
Model | Accuracy
-- | --
Random Forest | 24.84%
XGBoost | 24.84%

<p>The real test set contains 24.5% LFP and 75.5% NMC. Both models therefore performed almost exactly like a model that always predicts LFP.</p><p>The classification results showed that:</p><ul><li><p><strong>LFP recall:</strong> 100%</p></li><li><p><strong>NMC recall:</strong> 1%</p></li></ul><p>This means that almost all real NMC cycles were classified as LFP.

### Conclusion
The corrected sim to real test shows that the classifier trained on PyBaMM simulated data does <strong>not generalize to the real battery data</strong> with the current approach.</p><p>This is an important difference from the high accuracies obtained on simulated test data. Those results show that the model can distinguish LFP and NMC within the simulated data, but the same learned patterns do not transfer to the real cells.</p><p>The poor real world performance may be caused by differences between the simulated and real batteries, such as the PyBaMM parameter sets, sampling methods, discharge protocols, C rates, or the limited variation included in the simulations.</p><p>The results from the original real data test should therefore be considered invalid for evaluating chemistry classification, since the script was not performing the intended evaluation and the data contained strong device related confounding.</p><p>A useful next step would be to increase the variation in the simulated data, for example by using more NMC parameter sets, a wider range of C rates, and a wider range of SOH values, and then test whether this improves transfer to real battery data.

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

Then, the script ml_pipeline_calce.py can be run. This script trains a classifier to distinguish battery chemistry from engineered discharged features, and then evaluates the model on either a held-out synthetic split or a real experimental test set, if available. 

* The main function run_ml_pipeline accepts both the synthetic feature training set and the optional experimental dataset. The synthetic feature table is loaded and its metadata columns are excluded from feature training. If a real dataset is provided, the features are restricted to the intersection of synthetic and real columns. The feature matrix target vector is built and mathematically impossible values are cleaned up before training. String target labels such as "NMC" and "LFP" are encoded into numerical values that can be trained on. If real data is provided, the sim-to-real evaluation mode is run, where the model is trained on synthetic data and evaluated on experimental data. SimpleImputer() fills missing values with the median and StandardScaler() standardizes the feature values so that classifiers like XGBoost and tree-based models behave more consistently. The pipeline compares two classifiers, random forest and XGBoost. The classification accuracy is calculated for both models and the best model is kept. The script also contains a section where a pre trained model can be used and fine-tuned (transfer learning), but is not used in this particular case. A classification report including precision, recall, F1-score and support is printed for each chemistry class. Artifacts are saved and a confusion matrix and a feature importance graph is plotted. 


### Results
In short: 
* build_calce_dataset.py builds a merged dataset consisting of 4 experimental batteries from 171 153 rows of data. 

* feature_engineering_calce.py uses data from 4 experimental batteries to produce approximately 23 voltage bin columns. No plots of dV/dQ are produced this far. 

* ml_pipeline_calce.py produces this plot

<img width="2100" height="750" alt="image" src="https://github.com/user-attachments/assets/0038876a-3759-4fae-90f1-872e723ed3df" />

=============================================
MODEL PERFORMANCE COMPARISON
=============================================
Random Forest            : Accuracy = 100.00%
XGBoost                  : Accuracy = 100.00%
=============================================
Detailed Classification Report (Random Forest):
              precision    recall  f1-score   support

         LFP       1.00      1.00      1.00         2
         NMC       1.00      1.00      1.00         2

    accuracy                           1.00         4
   macro avg       1.00      1.00      1.00         4
weighted avg       1.00      1.00      1.00         4

### Conclusion
This part of the pipeline has produced a framework in which experimental data can be used for validation of simulated data pipeline. However, the amount of experimental data is too little. In this case, only 4 experimental batteries were tested. Even though the accuracy is perfect (100%), this result needs to be 

## Test 2: CALCE experimental data

### Retrieving data
To test the simulated training data pipeline on experimental data, the folder `experimental/09_calce_data_integration` was created. Experimental data was downloaded from the [CALCE Battery Data repository](https://calce.umd.edu/battery-data). Specifically, INR 18650-20R data for cell chemistry LiNiMnCo/Graphite (Samples 1 and 2 at 25°C) and A123 battery data (low-current OCV file at 25°C) for cell chemistry LiFePO4 were downloaded. 

### Pipeline workflow

#### 1. Build merged experimental dataset (`build_calce_dataset.py`)
The main purpose of this script is to turn raw CALCE experimental battery data into a single, standardized dataset that can be used in a machine learning pipeline. The script consists of two main stages: first, processing each raw CALCE file individually, and second, merging all processed files into one unified `.csv` file. 

* The function `parse_calce_discharge_file` handles one battery file at a time. Varying column names are mapped to project-standard names, making the output compatible with the feature engineering pipeline, and units are standardized. Discharge segments are filtered out based on current or voltage trends. Capacity and SOH are computed if not already known (SOH values are also clamped to an interval of $[0.5, 1.0]$). Metadata columns are also normalized. 
* The function `merge_calce_dataset` collects all CALCE files into a merged dataset. The script uses file names as a proxy for battery type to add a label to the raw data. The folder is searched recursively for files matching the filename pattern, valid file types are filtered, and `parse_calce_discharge_file` is called for each match. All traces are concatenated into one large table, and the final output is saved as a `.csv` file. 

#### 2. Feature engineering (`feature_engineering_calce.py`)
The file `feature_engineering_calce.py`, based on the workflow of `feature_engineering_const_random.py`, turns raw time-series data into a single feature table. The feature table has one row per battery and uses voltage-binned $dV/dQ$ features. 

* The main function `create_features_by_voltage_bins` uses the CALCE dataset as input to create the voltage-binned features. A unique `Battery_ID` is created from each battery trace, and voltage bin boundaries are defined. The script creates bins from 1.8 V to 4.3 V in increments of 0.1 V, resulting in bin names such as `dV_dQ_V_2.0_1.9`. 
* The script loops over each battery, ensuring discharges are processed in chronological order and missing capacities are replaced. Voltage and capacity differences are computed to form $dV/dQ$ ratios, non-feature metadata is collected, and values are binned by voltage. For each voltage bin, all $dV/dQ$ entries are averaged into scalar values suitable for machine learning input. Voltage bins with no data across any batteries are removed to shrink the feature table before saving the output to a `.csv` file. 

Some of the key differences between `feature_engineering_calce.py` and `feature_engineering_const_random.py` are:
* **Noise filtering and smoothing:** The script for experimental data calculates voltage and capacity differences directly, whereas the script for synthetic data implements a Savitzky-Golay filter to smooth out simulation noise while preserving main peaks and slopes before calculating derivatives. This prevents division-by-zero or numerical explosion errors. 
* **Battery ID assignment:** For experimental data, the `Battery_ID` is assigned directly from the `Variation_ID` column. For synthetic data, a unique numeric battery ID is generated by grouping across multiple simulation parameters (chemistry, size multiplier, SOH, etc.).

#### 3. ML pipeline (`ml_pipeline_calce.py`)
Since the goal of this pipeline is to train the classifier on synthetic data and evaluate it on experimental data, synthetic data must be generated first. This is done by running `simulate_batteries.py` and `feature_engineering_simulated.py` located in `experiments/09_calce_data_integration`. These files are copies of the original generation scripts except for one modification in feature engineering: this version disables the chemistry coverage rule (see *Handling missing data (NaNs)*), as that filter would otherwise aggressively drop high-voltage features needed for classification. 

To handle missing values on the experimental test set (which is entirely new to the model), `SimpleImputer(strategy="median")` replaces any remaining `NaN`s with numerical median values. 

The script `ml_pipeline_calce.py` trains a classifier to distinguish battery chemistry from engineered discharge features and evaluates it against the real experimental test set:
* The main function `run_ml_pipeline` accepts both the synthetic feature training set and the optional experimental dataset. Metadata columns are excluded from training, and feature sets are aligned to the intersection of both columns. Target labels ("NMC" and "LFP") are encoded into numerical values. 
* `SimpleImputer` fills missing values with the median, and `StandardScaler` standardizes feature values so that models like Random Forest and XGBoost behave consistently. 
* The pipeline compares Random Forest and XGBoost classifiers, calculates accuracy metrics, prints a classification report (precision, recall, F1-score, and support), and generates artifact outputs including a confusion matrix and feature importance plot.

### Results
* `build_calce_dataset.py` builds a merged dataset consisting of 4 experimental batteries compiled from 171,153 rows of data. 
* `feature_engineering_calce.py` uses data from the 4 experimental batteries to produce approximately 23 voltage bin columns. 
* `ml_pipeline_calce.py` produces the evaluation metrics shown below:

<img width="2100" height="750" alt="image" src="https://github.com/user-attachments/assets/0038876a-3759-4fae-90f1-872e723ed3df" />

```text
=============================================
MODEL PERFORMANCE COMPARISON
=============================================
Random Forest             : Accuracy = 100.00%
XGBoost                   : Accuracy = 100.00%
=============================================
Detailed Classification Report (Random Forest):
              precision    recall  f1-score   support

         LFP       1.00      1.00      1.00         2
         NMC       1.00      1.00      1.00         2

    accuracy                           1.00         4
   macro avg       1.00      1.00      1.00         4
weighted avg       1.00      1.00      1.00         4

```text

This part of the project successfully established a functional Sim-to-Real framework where experimental data can be used to validate models trained entirely on synthetic simulation data. While the initial evaluation yielded a 100% accuracy score, this test set was limited to 4 experimental battery cells. Moving forward, this validation pipeline needs to be expanded to a larger, more diverse collection of experimental batteries and aging states to ensure robust real-world generalization across varying operating conditions.