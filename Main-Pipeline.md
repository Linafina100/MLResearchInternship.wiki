# Methodology and Pipeline Architecture

## Introduction
The core objective of this project is to develop a robust, scalable pipeline for classifying electric vehicle battery chemistries (LFP vs. NMC) using partial discharge curves. To achieve this, we required a system that could generate synthetic data, extract physically meaningful features, and train machine learning models while remaining highly resistant to data leakage and overfitting. This section outlines the evolution of our methodology and the resulting architecture.

## Phase 1: Baseline Recreation and Initial Testing
Initially, the methodology proposed in _Identification of cell chemistries in lithium-ion batteries: Improving the assessment for recycling and second-life_ by Wett et al. was recreated using PyBaMM, introducing several key modifications:

* While the original article compared four machine learning models, we opted to proceed with their best-performing model, Random Forest. Additionally, we introduced XGBoost, a sequential ensemble model based on gradient boosting.
* We implemented State of Charge (SOC) binning instead of positional binning to create more realistic features.
* The simulation of NMC batteries was standardized by exclusively utilizing the Chen2020 parameter set.
* The testing protocol was extended to include sequences of 20 and 25 OCV (Open Circuit Voltage) steps to increase feature resolution.

We then evaluated the model’s performance across different initial SOC intervals, since the real-world batteries we are targeting are typically received at a very low SOC. The accuracy remained suspiciously high across all tests, reaching 98% even when the initial SOC was limited to 0.05–0.20. 

## Phase 2: Injecting Realistic Noise and Resolving Leakage
The exceptionally high accuracy suggested that the model was relying on clean, uniform simulation data rather than learning robust, physical features. To address this, we introduced several modifications to the PyBaMM simulations to inject realistic noise and environmental variation:

* **Variable Ambient Temperature (0–35°C):** Simulated the effect of temperature on internal resistance by manually adjusting conductivity (~2% shift per degree from a 25°C baseline).
* **Decoupled Degradation Mechanisms (Capacity vs. Resistance):** We modeled capacity loss and resistance growth separately. Capacity was scaled directly based on the cell’s State of Health (SOH), while the internal resistance was adjusted using a random noise factor (0.8–1.2) together with the temperature coefficient. This ensures that cells with identical capacity loss can still exhibit different internal resistances and IR drops, better reflecting diverse real-world aging pathways.
* **Expanded NMC Parameter Sets:** Replaced the single Chen2020 configuration with a diverse array of parameter sets (Chen2020, Mohtat2020, and OKane2022) to capture a wider range of physical NMC behaviors.

Crucially, **SOC-based binning was replaced with absolute voltage bins**. This structural change eliminated target data leakage, as calculating SOC requires prior knowledge of the cell's capacity, whereas voltage is directly measurable independently of the battery's chemistry or size.

## Current Pipeline Architecture
Following these iterations, the pipeline stabilized into three modular script files:

* **`simulate_batteries.py`**: Handles the electrochemical simulations using PyBaMM. It generates the raw time-series discharge data (voltage, current, etc.) while injecting the randomized noise for temperature, SOH, and internal resistance.
* **`feature_engineering.py`**: Processes the raw simulation output into machine learning-ready datasets. It groups the data by individual cells, calculates the differential voltage ($dV/dQ$), maps these values into absolute voltage bins, and applies a strict 20% mutual coverage filter to eliminate data leakage.
* **`ml_pipeline.py`**: Orchestrates the machine learning phase. It ingests the engineered features, manages data preprocessing (scaling and imputing), trains the classification models (Random Forest and XGBoost), and evaluates their predictive accuracy.

### Directory Structure
To maintain a clean and reproducible workflow, the project utilizes a strict directory structure:

* **`data/`**: Contains synthesized CSV files, including raw PyBaMM time-series outputs, extracted ML features, simulation failure logs, and generated plots.
* **`experiments/`**: Acts as a sandbox environment. It stores isolated copies of scripts and results (such as `RESULTS.md` summaries) from different tests (e.g., continuous discharge vs. variable pulse rates). This keeps experimental prototyping strictly separated from the core pipeline.
* **`models/`**: Contains the trained classifier and all exported preprocessing artifacts needed to make predictions on new battery data during production deployment. 
  * `best_battery_classifier.joblib`: The selected trained model.
  * `feature_imputer.joblib`: The fitted imputer used to handle missing feature values.
  * `feature_scaler.joblib`: Stores the fitted scaling transformation applied to features before prediction.
  * `label_encoder.joblib`: Converts between battery chemistry labels and their numerical representations.
  * `feature_names.json`: Stores the feature names and their required order to guarantee column alignment.

## Summary
By systematically addressing data leakage through absolute voltage binning and enforcing robust feature engineering over varied simulation parameters, the current architecture ensures that our models learn genuine electrochemical dynamics. The pipeline is now highly modular, mathematically sound, and prepared for integration with real-world, unlabeled battery data.