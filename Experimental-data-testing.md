# Experimental data testing
## Introduction
To determine the real-world applicability of the simulation-trained workflow, the machine learning pipeline was validated against experimental battery data.

## Test 1 (LINA)


### Data

- **LFP**: `DownloadedData/ENSAYOSBATERIA/` — a single real LFP cell
  (LiFePO4 32700, 6000mAh), 579 discharge cycle files (rest -> 6A
  discharge to 2.5V cutoff -> rest, ~1Hz sampling).
- **NMC**: `DownloadedData/Dataset_2_NCM_battery/` — 3 real NMC cells, one
  per test temperature (`CY25-05_1-#1`, `CY35-05_1-#1`, `CY45-05_1-#1`),
  1782 cycles total, from a published study (Zhu et al., *Nature
  Communications* 2022).

`parse_real_lfp.py` and `parse_real_nmc.py` reshape both into the
(`Time [s]`, `Voltage [V]`, `Capacity [A.h]`, `Chemistry`, `Variation_ID`)
format `experiments/03_continuous_discharge_soc_sweep/feature_engineering_continuous.py`
expects (unchanged, reused directly), with capacity derived by integrating
discharge current for LFP and taken directly from the NMC files' own
per-cycle `Q discharge/mA.h` column (confirmed to reset to 0 every cycle).
`ml_pipeline.py` (unchanged, repo root) then runs a plain train/test split
on the combined result — 2359 real batteries (577 LFP cycles + 1782 NMC
cycles survived the feature extraction).

## Result: 100% accuracy — and why that's not a real finding

| Model | Accuracy |
|---|---|
| Random Forest | 100.00% |
| XGBoost | 100.00% |

Given this session's whole methodology, a perfect score on the first try
is the number to be *most* suspicious of, not pleased with — so before
reporting this as "the pipeline works on real data," a direct control was
run: **relabel the 3 NMC cells by their own device identity (CY25 vs CY35
vs CY45) instead of by chemistry, and run the identical
feature-extraction + training pipeline.**

| Task | Accuracy |
|---|---|
| LFP vs. NMC (chemistry) | 100.00% |
| NMC cell A vs. B vs. C (same chemistry, different physical devices) | **100.00%** |

**The pipeline distinguishes the three same-chemistry NMC cells from each
other exactly as perfectly as it distinguishes LFP from NMC.** This
proves the "chemistry" result is not measuring chemistry at all — it's
picking up whatever makes each physical setup distinguishable, and
chemistry happens to be confounded with that in this dataset.

## Why the confound is so severe here

- **Sample size**: 1 physical LFP cell vs. 3 physical NMC cells. Every
  single LFP example comes from the exact same device, tested on the
  exact same rig, under the exact same fixed protocol (6A, 2.5V cutoff).
  There is no independent second LFP cell to check whether the "LFP
  signature" generalizes past this one unit.
- **The train/test split only guards against same-*cycle* leakage, not
  same-*device* leakage.** `Battery_ID` here is unique per cycle, so
  `StratifiedGroupKFold` correctly keeps any single cycle out of both
  train and test — but hundreds of *other* cycles from that same physical
  LFP cell (and the same physical NMC cells) are still in the training
  set whenever a given cycle is held out for test. The model can trivially
  memorize each specific device's fingerprint from its many other cycles.
- **Wildly different measurement setups.** LFP data is uniformly sampled
  at 1Hz (median dt = 1.0s); the NMC files have adaptive, much coarser
  sampling (median dt ~16.4s across a full cycle). Different labs,
  different cyclers, different protocols (a fixed 6A/2.5V rig vs. a
  temperature-controlled study at 25/35/45C) — any of these alone could
  give a classifier more than enough non-chemistry signal to separate the
  groups perfectly, and the NMC-vs-NMC control shows exactly that kind of
  signal is present and dominant.

## Conclusion

This experiment does **not** provide evidence that the voltage-bin
dV/dQ approach classifies real LFP vs. NMC cells correctly. It only shows
that with this specific data (1 device per one class, 3 devices from a
different lab for the other), *something* about the setups is trivially
separable — most likely equipment/protocol/sampling artifacts, not
chemistry. A real test of this kind needs, at minimum:

1. **Multiple independent physical cells per chemistry** (not 1 vs. 3),
   ideally several of each.
2. **The same lab, equipment, and test protocol for both chemistries** —
   varying only the chemistry, the way the synthetic simulations
   deliberately vary only chemistry while holding capacity, protocol, and
   noise model fixed.
3. **Splitting by physical cell, not by cycle** — every cycle from a
   given physical device should land entirely in train or entirely in
   test, never both, so the model cannot memorize per-device fingerprints
   across the split.

Until data meeting those conditions is available, this real-data
combination cannot be used to validate (or invalidate) the classification
approach.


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