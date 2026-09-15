Initially, the methodology proposed in _Identification of cell chemistries in lithium-ion batteries: Improving the assessment for recycling and second-life_ by Wett et al. was recreated using PyBaMM, introducing several key modifications:

* While the original article compared four machine learning models, we opted to proceed with their best-performing model, Random Forest. Additionally, we introduced XGBoost, a sequential ensemble model based on gradient boosting.

* We implemented State of Charge (SOC) binning instead of positional binning to create a more realistic features.

* The simulation of NMC batteries was done only using the Chen2020 parameter set.

* The testing protocol was extended to include sequences of 20 and 25 OCV (Open Circuit Voltage) steps to increase feature resolution.

We then evaluated the model’s performance across different initial SOC intervals, since the real world batteries we are targeting are typically received at a very low SOC. The accuracy remained very high across all tests, reaching 98% even when the initial SOC was limited to 0.05–0.20. 

However, this suggested that the model might be relying on the clean simulation data rather than learning robust physical features. To address this, we introduced several modifications to the PyBaMM simulations to add more realistic noise and variation.

* Variable Ambient Temperature (0–35°C): Simulated the effect of temperature on internal resistance by manually adjusting conductivity (~2% shift per degree from a 25°C baseline).
* Decoupled Degradation Mechanisms (Capacity vs. Resistance): We modeled capacity loss and resistance growth separately. Capacity was scaled directly based on the cell’s State of Health (SOH), while the internal resistance was adjusted using a random noise factor (0.8–1.2) together with the temperature coefficient. This means that cells with the same capacity loss can still have different internal resistances and IR drops, better reflecting the different aging behaviors seen in real world batteries.
* Expanded NMC Parameter Sets: Replaced the single Chen2020 configuration with a diverse array of parameter sets (Chen2020, Mohtat2020, and OKane2022) to capture a wider range of physical NMC behaviors.

Additionally SOC-based binning was replaced with absolute voltage bins. This eliminates target data leakage, as calculating SOC requires prior knowledge of the cell's capacity, whereas voltage is directly measurable independently of chemistry or size.

The pipeline at this point consisted of three main script files: simulate_batteries.py, feature_engineering.py and ml_pipeline.py.
* simulate_batteries.py: Handles the electrochemical simulations using PyBaMM. It generates the raw time-series discharge data (voltage, current, etc.) while injecting the randomized noise for temperature, SOH, and internal resistance.
* feature_engineering.py: Processes the raw simulation output into machine learning-ready datasets. It groups the data by individual cells, calculates the differential voltage ($dV/dQ$), maps these values into absolute voltage bins, and applies the strict 20% mutual coverage filter to eliminate data leakage.
* ml_pipeline.py: Orchestrates the machine learning phase. It ingests the engineered features, manages data preprocessing (scaling and imputing), trains the classification models (such as Random Forest and XGBoost), and evaluates their predictive accuracy.

The pipeline also uses a clear directory structure. The **`data/`** folder contains synthesized CSV files, including both raw PyBaMM outputs and extracted ML features, as well as plots and simulation logs. The **`models/`** folder contains the exported files needed for production deployment, such as the trained classifier, scaler, imputer, and feature lists. 

The **`models/`** directory contains the trained classifier and all preprocessing artifacts needed to make predictions on new battery data:

* **`best_battery_classifier.joblib`**: The selected trained model used to predict battery chemistry.
* **`feature_imputer.joblib`**: The fitted imputer used to handle missing feature values.
* **`feature_names.json`**: Stores the feature names and their required order.
* **`label_encoder.joblib`**: Converts between battery chemistry labels and their numerical representations.
* **`feature_scaler.joblib`**: Stores the fitted scaling transformation applied to features before prediction.

Together, these files allow the trained pipeline to be applied consistently to new data without retraining the model. Finally, **`experiments/`** is used to store copies of scripts and results from different tests, such as `RESULTS.md` summaries, keeping these experiments separate from the core pipeline.

