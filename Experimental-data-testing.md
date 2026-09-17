# Experimental data testing

## Introduction
To test the simulated training data pipeline on experimental data the folder experimental/09_calce_data_integration was created. Experimental data was downloaded from https://calce.umd.edu/battery-data. INR 18650-20R data for cell chemistry LiNiMnCo/Graphite (Sample 1 and 2 at 25 degrees celcius) and A123 Battery data (low-current OCV file for 25 degrees celcius) for cell chemistry LiFePO4 was downloaded. 

To validate our PyBaMM-simulated, the training pipeline was tested against real-world data. The testing was performed with two different experimental data sources. The first approach evaluates the model on a dataset of continuous discharge cycles, combining data from two independent studies for each battery chemistry into a single dataset. The second test evaluates the model on a set of cells from the CALCE battery database. 

## architectural changes and design decisions
is this what has changed?
- maybe write this later 


## Pipeline workflow
overall pipeline workflow  - graph thing to see how fiels contribute to ml_pipeline_calce.py?


### 1. Build merged experimental dataset (build_calce_dataset.py)
The main purpose of this script is to turn raw CALCE experimental battery data into a single, standardized dataset that can we used in an machine learning pipeline. The script consists of two main stages, first processing of each raw CALCE file individually and secondly merging of all processed files into one merged .CSV file. 

* The function parse_calce_discharge_file handles one battery file at time. Variating column names are mapped to project-standard names, making the output compatible with the feature engineering pipeline. Units are also standardized. Discharge segments are filtered out based on current or voltage trends. Capacity and SOH are computed if not already known (SOH values are also clamped into an interval of [0.5, 0.1]). Metadata columns are also standardized. 

* The function merge_calce_dataset collects all CALCE files into a merged dataset. The script uses file names as a proxy for battery type to add a lable to the raw data. The folder is searched through recursively for files matching the filename pattern. Files of valid file types are filtered and parse_calce_discharge_file is called for each match. All traces are concatenated into one large table. The output is saved in a .csv file. 



### 2. Feature engineering 
started from feature engi in 05_cont but with mdoerations to be able to take the different input which is the outout from build calce dataset.py. 
some of the changes are written in ella ant ons 16/9. write some of these but then mostly focus on what the script acutally does 

### 3. ML pipeline 
Before ml pipeline calce can be run, we need to obtain simulated synthetic data to train the ml pipeline calce on before it can test on experimental data. Explain this pipeline. Calce pipeline is built to be compatible with experiments/06_cont (the sim battereis and feature engi). in this feature engi a section has been commented out min_chemistry_coverage block "mutal average coverage rule" see section X in wiki. This is handled by simple imputer in ml pipeine. purpose was to increase no of features put into the ml classifier to increase accuracy. data leakage does not seem to be a problem because training and testing data is cmopletely different and testing acc is high

## Results
from build_calce_dataset.py : 4 experimental batteries
- ml pipeline clace output graph after commenting out nan block
- accuracy before and after commenting out nan block

## Limitaitons
- only 4 batteries experimetna datapoints. too little to draw larger conclusions 