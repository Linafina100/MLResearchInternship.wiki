# Continuous Constant-Current Discharge Architecture

## Introduction
Our initial workflow evaluated pulsed discharge protocols—discharging cells for 30 minutes followed by a 1-hour relaxation period, repeated across 5, 10, 15, 20, and 25 step sequences to reproduce the methodology of Wett et al. (2024). However, open-source experimental battery repositories lack comparable pulse-relaxation profiles, typically recording continuous constant-current (CC) discharge routines instead. To facilitate robust sim-to-real transfer, the pipeline was transitioned to continuous CC discharge.

---

## Architectural Changes & Design Decisions

* **Voltage-Domain vs. SOC-Domain Binning:** Real-world battery management systems (BMS) cannot directly measure true State-of-Charge (SOC). Features are extracted over fixed voltage windows rather than SOC bins, avoiding circular dependencies on unobservable states.
* **Cutoff Limits ($V_{\min}$):** Simulating discharge down to $0.0\text{ V}$ causes PyBaMM differential-algebraic equation (DAE) solver divergence because the Single Particle Model (SPM) assumes intercalation continues indefinitely without modeling copper dissolution or phase collapse. Furthermore, terminal voltages below $1.8\text{ V}$ contain sparse, noise-dominated measurements that offer minimal chemistry separation. Cutoffs are fixed to **$1.5\text{ V}$ (LFP)** and **$1.8\text{ V}$ (NMC)**.
* **Sampling C-Rate over Current ($I$):** Current scales directly with cell size ($I = \text{C-rate} \times \text{Capacity}$); varying current independently would introduce a physical footprint shortcut for the classifier. Randomizing the C-rate forces models to learn invariant kinetic shifts ($IR$-drop) rather than absolute current magnitudes.
* **Fault-Tolerant Sweeps:** Individual solver failures are captured by a dedicated logging wrapper (`FAILURE_LOG`), preventing single-cell numerical issues from terminating automated batch sweeps.
* **Decoupled Orchestration:** File paths, SOC intervals, and backend display settings are dynamically controlled via environment variables, allowing scripts to execute standalone or through the sweep orchestrator.

---

## Pipeline Workflow: Randomized C-Rate Protocol

In this configuration, operational parameters are randomly sampled to evaluate classifier robustness under variable load, temperature, and aging conditions.
### 0. Automated Sweep Orchestrator (`sweep_const_discharge_random.py`)

To evaluate model sensitivity against partial State-of-Charge operating windows, a master controller coordinates batch executions across four discrete SOC intervals: **`1.0–0.7`**, **`0.8–0.5`**, **`0.6–0.3`**, and **`0.4–0.1`**.

* **Subprocess Execution & Isolation:** Calls `simulate_batteries_const_random.py` via `subprocess.run` while dynamically injecting `SOC_RANGE_MIN`, `SOC_RANGE_MAX`, run paths, and `MPLBACKEND="Agg"` through environment variables. This ensures complete memory isolation and prevents GUI blocking across long simulation runs.
* **Modular Pipeline Chaining:** For each interval, the script automatically pipes raw simulation CSVs into `create_features_by_voltage_bins_continuous(...)`, saves the $\mathrm{d}V/\mathrm{d}Q$ profile plots, and hands off the engineered features directly to `run_ml_pipeline(...)`.
* **Artifact Segregation:** Dynamically generates interval-specific subfolders (`data/continuous_soc_<interval>/`) to store isolated `raw/`, `features/`, `plots/`, and `models/` artifacts without cross-interval file collision.
* **Automated Aggregation:** Extracts Random Forest and XGBoost validation accuracies, surviving voltage bins, and top feature weights per slice, compiling a comparative overview table saved to `continuous_discharge_soc_sweep_results.csv`.
* **Exception Recovery:** Uses internal `try/except` wrappers around each interval pass, logging unexpected numerical or script errors into the results summary while continuing the remaining sweeps without terminating.

### 1. Simulation (`simulate_batteries_const_random.py`)

* **Parameter Sampling:** Evaluates 3 cell sizes ($1.2\text{ Ah}$, $2.0\text{ Ah}$, $3.5\text{ Ah}$) across 83 variations each, producing 249 discharge curves per chemistry (498 total).
* **Operational Variations:**
  * **C-Rate:** Uniformly sampled between $0.2\text{C}$ and $1.0\text{C}$.
  * **Starting SOC:** Configurable sweep intervals (e.g., $0.1\text{--}0.4$, $0.7\text{--}1.0$).
  * **State-of-Health (SOH):** Sampled between $0.60$ and $0.85$ to simulate loss of lithium inventory (LLI) and active material (LAM).
  * **Ambient Temperature:** Sampled between $0^\circ\text{C}$ and $35^\circ\text{C}$ with temperature-adjusted electrolyte conductivity.
  * **Sensor Noise:** Zero-mean Gaussian noise ($\sigma = 1\text{ mV}$) injected into terminal voltage measurements.
* **Outputs:**
  * Raw dataset: `continuous_synthetic_battery_data.csv`
  * Diagnostic failures: `simulation_failures.csv`
  * Dual-panel inspection plot: `discharge_curves_soc_X.X-X.X.png` (displays raw terminal voltage vs. capacity alongside C-rate-normalized curves illustrating ohmic polarization).

### 2. Feature Engineering (`feature_engineering_const_random.py`)

* **Run Tracking:** Assigns unique integer `Battery_ID`s based on design parameter tuples (`Chemistry`, `Size_Multiplier`, `SOH`, `Initial_SOC`, `Variation_ID`) to prevent collisions across runs with similar values.
* **Voltage Grid:** Discretizes the trajectory into $0.1\text{ V}$ bins spanning $1.5\text{ V}$ to $4.3\text{ V}$.
* **Derivative Smoothing:** Applies a Savitzky-Golay filter (window length $\le 21$, 2nd-order polynomial) to prevent $\mathrm{d}V/\mathrm{d}Q$ divergence caused by finite-difference noise. Transitions where $\Delta Q \le 10^{-5}\text{ Ah}$ are dropped.
* **Bin Aggregation:** Points falling within each $0.1\text{ V}$ interval are averaged; unvisited bins remain `NaN`. Bins that are empty across all runs in an interval are dropped automatically.
* **Outputs:**
  * Clean feature table: `ml_features_continuous.csv`
  * Feature profile plot: `dvdq_profiles_soc_X.X-X.X.png` (traces individual runs alongside chemistry mean profiles).

### 3. Machine Learning Pipeline (`ml_pipeline_const_random.py`)

* **Data Partitioning:** Uses a 5-fold `StratifiedGroupKFold` on `Battery_ID` to ensure no individual cell's time-series points leak between training and testing splits. Supports direct sim-to-real evaluation if an experimental dataset is supplied.
* **Data Sanitization:** Metadata columns (e.g., `Target_Capacity_Ah`, `C_Rate`, `Temperature`) are stripped to force classification based solely on $\mathrm{d}V/\mathrm{d}Q$ dynamics.
* **Preprocessing:** Applies median imputation and standard scaling fitted strictly to the training fold.
* **Classifiers:** Benchmarks `RandomForestClassifier` against `XGBClassifier`.
* **Outputs:**
  * Trained pipeline artifacts: Model (`.joblib`), scaler, imputer, label encoder, and feature column list.
  * Diagnostic plots: `ml_eval_plots_soc_X.X-X.X.png` (Confusion matrix and top 10 feature importances).

---

## Experimental Observations

* **Discharge Behavior:** LFP exhibits an extensive flat voltage plateau near $3.2\text{--}3.3\text{ V}$, whereas NMC maintains a steady slope across its discharge trajectory. Increased C-rates introduce visible vertical offsets ($IR$ drop) without altering intrinsic phase-change slopes.
* **$\mathrm{d}V/\mathrm{d}Q$ Signatures:** LFP features cluster near zero across the plateau region ($3.2\text{ V} \le V \le 3.4\text{ V}$), while NMC maintains negative differential gradients throughout active discharge.
* **Classification Accuracy:** Random Forest and XGBoost achieve near 100$\%$ classification accuracy across all tested SOC windows. Even within partial SOC slices lacking high-voltage NMC signatures, the subtle differential resistance differences within the plateau provide sufficient signal for chemistry separation.

---

## Next Steps: Predefined C-Rate Benchmark
*(To be completed: Comparative analysis using deterministic C-rate steps [e.g., 0.2C, 0.5C, 1.0C] to isolate kinetic aging effects from operational load variance).*