# Experimental data testing

## Introduction
To test the simulated training data pipeline on experimental data the folder experimental/09_calce_data_integration was created. Experimental data was downloaded from https://calce.umd.edu/battery-data. INR 18650-20R data for cell chemistry LiNiMnCo/Graphite (Sample 1 and 2 at 25 degrees celcius) and A123 Battery data (low-current OCV file for 25 degrees celcius) for cell chemistry LiFePO4 was downloaded. 
r

## architectural changes and design decisions
is this what has changed?
- maybe write this later 


## Pipeline workflow
overall pipeline workflow  - graph thing to see how fiels contribute to ml_pipeline_calce.py?


### 1. Build merged calce dataset
build_calce_dataset.py.
the resulting .xlsx files were merged into one file containing all input data by the script build_calce_dataset.py. 
reuslted in 4 experimental datapoints 

### 2. Feature engineering 
started from feature engi in 05_cont but with mdoerations to be able to take the different input which is the outout from build calce dataset.py. 
some of the changes are written in ella ant ons 16/9. write some of these but then mostly focus on what the script acutally does 

### 3. ML pipeline 
Before ml pipeline calce can be run, we need to obtain simulated synthetic data to train the ml pipeline calce on before it can test on experimental data. Explain this pipeline. Calce pipeline is built to be compatible with experiments/06_cont (the sim battereis and feature engi). in this feature engi a section has been commented out min_chemistry_coverage block "mutal average coverage rule" see section X in wiki. This is handled by simple imputer in ml pipeine. purpose was to increase no of features put into the ml classifier to increase accuracy. data leakage does not seem to be a problem because training and testing data is cmopletely different and testing acc is high

## Results
- ml pipeline clace output graph after commenting out nan block
- accuracy before and after commenting out nan block

## Limitaitons
- only 4 batteries experimetna datapoints. too little to draw larger conclusions 