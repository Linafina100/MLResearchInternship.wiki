# Continuous Constant-Current Discharge Architecture

## Introduction
Our initial workflow evaluated pulsed discharge protocols—discharging cells for 30 minutes followed by a 1-hour relaxation period, repeated across 5, 10, 15, 20, and 25 step sequences to reproduce the methodology of Wett et al. (2024). However, open-source experimental battery repositories lack comparable pulse-relaxation profiles, typically recording continuous constant-current (CC) discharge routines instead. To facilitate robust sim-to-real transfer, the pipeline was transitioned to continuous CC discharge.

Five distinct experimental configurations were evaluated:

* **03_continuous_discharge_soc_sweep (Continuous Discharge + SOC Sweep):** Replaced the pulsed protocol with continuous constant-current discharge (fixed 0.6C, no rests) across four partial SOC-availability windows (0.7–1.0, 0.5–0.8, 0.3–0.6, and 0.1–0.4). Derivatives ($\mathrm{d}V/\mathrm{d}Q$) were computed between consecutive raw samples rather than anchored to pulse transitions.
* **04_pulse_variable_discharge_soc_sweep (Pulse Protocol with Randomized C-Rate):** Evaluated pulse discharge with per-battery uniform random C-rate sampling (0.1C–0.5C). This degraded feature retention: only the highest-SOC window (0.7–1.0) retained active bins (81.6% coverage), while the lower three windows collapsed to zero surviving bins. Diagnostic tracing identified a sampling-resolution failure: because voltage is logged only once per pulse, higher currents induce larger step-to-step $\Delta V$ drops that skip over fixed 0.1V bins entirely.
* **05_bin_interpolation_fix (Interpolation Diagnostic for Pulse Mode):** Tested assigning pulse $\mathrm{d}V/\mathrm{d}Q$ derivatives across all intermediate 0.1V bins spanned by the voltage drop. While multi-bin assignment improved bin population in populated regions, it could not restore the collapsed lower intervals because the underlying chemistries lacked mutual voltage overlap.
* **06_cont_random_discharge_soc_sweep (Continuous Discharge + Randomized C-Rate + Lower Cutoffs):** Combined continuous discharge with per-cell randomized C-rates (uniform 0.2C–1.0C) and lowered terminal cutoffs (LFP: 1.8V $\rightarrow$ 1.5V; NMC: 2.3V $\rightarrow$ 1.8V). Continuous adaptive time-stepping resolved the bin-skipping issue, maintaining 89–99% classification accuracy across 6–8 surviving bins.
* **10_constant_current_three (Continuous Discharge + Predefined Deterministic C-Rates):** Replaced continuous uniform C-rate sampling with a deterministic nested grid evaluating three discrete operational loads (0.2C, 0.5C, and 1.0C). This isolated operational load variance from underlying kinetic degradation, maintaining 95–100% accuracy across all partial SOC slices.

The methodologies and comparative results for **06_cont_random_discharge_soc_sweep** and **10_constant_current_three** are detailed below.

---

## General Architectural Changes & Design Decisions

* **Voltage-Domain vs. SOC-Domain Binning:** Real-world battery management systems (BMS) cannot directly observe absolute State-of-Charge (SOC). Features are extracted over fixed voltage windows rather than SOC bins, avoiding circular dependencies on unobservable internal states.
* **Cutoff Limits ($V_{\min}$):** Simulating discharge down to $0.0\text{ V}$ causes PyBaMM differential-algebraic equation (DAE) solver divergence because the Single Particle Model (SPM) assumes intercalation continues indefinitely without modeling copper dissolution or phase collapse. Terminal voltages below $1.8\text{ V}$ contain sparse, noise-dominated measurements that provide minimal chemical separation. Lower boundaries are locked to **$1.5\text{ V}$ (LFP)** and **$1.8\text{ V}$ (NMC)**.
* **Sampling C-Rate over Absolute Current ($I$):** Current scales directly with physical cell capacity ($I = \text{C-rate} \times \text{Capacity}$)[cite: 3]. Sampling absolute current independently would allow classifiers to infer chemistry via cell footprint shortcuts. Controlling discharge by C-rate forces models to learn invariant kinetic shifts ($IR$-drop) and open-circuit potential gradients.
* **Fault-Tolerant Sweeps:** Numerical solver failures are intercepted by an execution wrapper (`FAILURE_LOG`), preventing isolated non-convergences from halting automated batch sweeps.
* **Decoupled Orchestration:** Target paths, SOC boundaries, and display drivers are injected via environment variables, allowing scripts to execute standalone or through sweep controllers.

---

## Pipeline Workflow: Randomized C-Rate Protocol

This configuration samples operational parameters across continuous distributions to test model robustness under variable loads, degradation states, and ambient temperatures.

### 0. Automated Sweep Orchestrator (`sweep_const_discharge_random.py`)

A master controller manages execution across four discrete SOC intervals: **`1.0–0.7`**, **`0.8–0.5`**, **`0.6–0.3`**, and **`0.4–0.1`**.

* **Subprocess Isolation:** Executes `simulate_batteries_const_random.py` via `subprocess.run`, injecting `SOC_RANGE_MIN`, `SOC_RANGE_MAX`, target paths, and `MPLBACKEND="Agg"` through environment variables to isolate process memory and prevent GUI blocking.
* **Modular Pipeline Chaining:** Pipes raw CSVs into `create_features_by_voltage_bins_continuous(...)`, saves profile plots, and feeds engineered features to `run_ml_pipeline(...)`.
* **Artifact Segregation:** Generates isolated run folders (`data/continuous_soc_<interval>/`) containing dedicated `raw/`, `features/`, `plots/`, and `models/` directories.
* **Automated Aggregation:** Collects validation accuracies, surviving voltage bins, and feature weights into `continuous_discharge_soc_sweep_results.csv`.
* **Exception Handling:** Wraps each interval in `try/except` blocks to record failures without halting subsequent sweeps.

### 1. Simulation (`simulate_batteries_const_random.py`)

* **Parameter Sampling:** Evaluates 3 cell sizes ($1.2\text{ Ah}$, $2.0\text{ Ah}$, $3.5\text{ Ah}$) across 83 variations each, producing 249 discharge curves per chemistry (498 total).
* **Operational Variations:**
  * **C-Rate:** Sampled uniformly between $0.2\text{C}$ and $1.0\text{C}$.
  * **Starting SOC:** Configured by the orchestrator (e.g., $0.1\text{--}0.4$, $0.7\text{--}1.0$).
  * **State-of-Health (SOH):** Sampled between $0.50$ and $0.85$ to simulate loss of lithium inventory (LLI) and active material (LAM).
  * **Ambient Temperature:** Sampled between $0^\circ\text{C}$ and $35^\circ\text{C}$ with temperature-compensated electrolyte conductivity.
  * **Sensor Noise:** Zero-mean Gaussian noise ($\sigma = 1\text{ mV}$) injected into terminal voltage.
* **Outputs:** `continuous_synthetic_battery_data.csv`, diagnostic failure logs, and dual-panel verification plots.

### 2. Feature Engineering (`feature_engineering_const_random.py`)

* **Run Tracking:** Assigns integer `Battery_ID`s to distinct parameter tuples (`Chemistry`, `Size_Multiplier`, `SOH`, `Initial_SOC`, `Variation_ID`)[cite: 1].
* **Voltage Grid:** Discretizes traces into $0.1\text{ V}$ bins spanning $1.5\text{ V}$ to $4.3\text{ V}$.
* **Derivative Smoothing:** Applies a Savitzky-Golay filter (window length $\le 21$, 2nd-order polynomial) to prevent numerical divergence; steps where $\Delta Q \le 10^{-5}\text{ Ah}$ are dropped.
* **Mutual Coverage Filter:** Drops bins where either chemistry achieves $<20\%$ coverage, preventing median imputation from generating artificial separation.
* **Outputs:** `ml_features_continuous.csv` and $\mathrm{d}V/\mathrm{d}Q$ trajectory plots.

### 3. Machine Learning Pipeline (`ml_pipeline_const_random.py`)

* **Data Partitioning:** Implements 5-fold `StratifiedGroupKFold` grouped on `Battery_ID` to prevent intra-battery data leakage.
* **Data Sanitization:** Strips physical cell sizing and operating metadata (e.g., `Target_Capacity_Ah`, `C_Rate`), forcing models to learn solely from $\mathrm{d}V/\mathrm{d}Q$ features.
* **Preprocessing:** Fits median imputation and standard scaling strictly within training folds.
* **Models:** Evaluates `RandomForestClassifier` against `XGBClassifier` (`colsample_bytree=0.8`).
* **Outputs:** Trained estimators (`.joblib`), scalers, encoders, and confusion matrix / importance plots.

---

## Experimental Observations: Randomized C-Rate Protocol

* **Discharge Behavior:** LFP exhibits an open-circuit voltage plateau near $3.2\text{--}3.3\text{ V}$, whereas NMC displays a continuous downward slope. Varying C-rates introduce continuous vertical offsets ($IR$-drop) without altering intrinsic phase-change slopes.
* **$\mathrm{d}V/\mathrm{d}Q$ Signatures:** LFP features concentrate near zero across the plateau ($3.2\text{ V} \le V \le 3.4\text{ V}$), whereas NMC maintains steep negative gradients throughout active discharge.

### Results (Post-Fix, SOH 50–85%, colsample_bytree=0.8)

| SOC Interval | RF Accuracy | XGB Accuracy | Surviving Bins | Runtime |
|---|---|---|---|---|
| 0.7–1.0 | 96.91% | 96.91% | 8 bins (`3.4–3.3` down to `2.7–2.6`) | 1.2 min |
| 0.5–0.8 | 98.96% | 98.96% | 8 bins (same range) | 1.2 min |
| 0.3–0.6 | 97.89% | 98.95% | 7 bins (`3.3–3.2` down to `2.7–2.6`) | 1.2 min |
| 0.1–0.4 | 89.47% | 90.53% | 6 bins (`3.2–3.1` down to `2.7–2.6`) | 1.2 min |

A full sweep across all four intervals completed in approximately 4.8 minutes. Across runs, 13 out of 498 solve attempts consistently failed. These failures occurred exclusively on NMC configurations crashing with `ValueError: Q_Li=... is outside the range of possible values`. High variance in sampled degradation and temperature parameters occasionally generated electrochemically invalid parameter combinations, triggering initialization rejections in PyBaMM before integration began. These failed runs were excluded entirely rather than imputed.

Widening the SOH range to 50–85% introduced realistic variance: severe degradation alters differential signatures, increasing overlap between aged LFP and aged NMC cells and lowering validation accuracy at deep discharge states.

#### High SOC (0.5–0.8)

Upper-middle discharge regimes exhibit distinct electrochemical signatures, producing 98.96% validation accuracy.

<img src="https://raw.githubusercontent.com/Linafina100/MLResearchInternship/main/experiments/06_cont_random_discharge_soc_sweep/plots/dvdq_profiles_soc_0.5-0.8.png" alt="dV/dQ profiles, SOC 0.5-0.8" width="600"/>

*Figure 1: Mean dV/dQ profiles for LFP and NMC at 0.5–0.8 SOC. Shaded bands represent variance across simulated batteries.*

<img src="https://raw.githubusercontent.com/Linafina100/MLResearchInternship/main/experiments/06_cont_random_discharge_soc_sweep/plots/ml_eval_plots_soc_0.5-0.8.png" alt="ML evaluation, SOC 0.5-0.8" width="600"/>

*Figure 2: XGBoost evaluation panel (Confusion Matrix and Top 10 Feature Importances) for the 0.5–0.8 SOC interval.*

LFP's mean profile remains flat near $0\text{ V/Ah}$, while NMC slopes downward. The model relies heavily on `dV_dQ_V_3.3_3.2` (41% relative weight), misclassifying only 1 of 96 holdout test samples.

#### Low SOC (0.1–0.4)

Deep discharge complicates separation, reducing accuracy to 90.53%.

<img src="https://raw.githubusercontent.com/Linafina100/MLResearchInternship/main/experiments/06_cont_random_discharge_soc_sweep/plots/discharge_curves_soc_0.1-0.4.png" alt="Discharge curves, SOC 0.1-0.4" width="600"/>

*Figure 3: Raw continuous discharge curves at 0.1–0.4 SOC. Traces exhibit significant voltage overlap under deep discharge.*

<img src="https://raw.githubusercontent.com/Linafina100/MLResearchInternship/main/experiments/06_cont_random_discharge_soc_sweep/plots/dvdq_profiles_soc_0.1-0.4.png" alt="dV/dQ profiles, SOC 0.1-0.4" width="600"/>

*Figure 4: dV/dQ profiles at 0.1–0.4 SOC.*

<img src="https://raw.githubusercontent.com/Linafina100/MLResearchInternship/main/experiments/06_cont_random_discharge_soc_sweep/plots/ml_eval_plots_soc_0.1-0.4.png" alt="ML evaluation, SOC 0.1-0.4" width="600"/>

*Figure 5: XGBoost evaluation panel (Confusion Matrix and Top 10 Feature Importances) for the 0.1–0.4 SOC interval.*

Because this window samples only the steep terminal stage of NMC, its mean profile shifts downward to $-28\text{ V/Ah}$. Simultaneously, LFP develops a downward slope ($-2$ to $-8\text{ V/Ah}$). Individual degradation variance causes distribution overlap, resulting in 9 misclassifications out of 95 test samples (4 LFP as NMC, 5 NMC as LFP).

---

## Pipeline Workflow: Predefined C-Rates Protocol

To isolate operational current variation from electrochemical degradation, the continuous random sampler was replaced with a deterministic grid over three predefined rates: **$0.2\text{C}$, $0.5\text{C}$, and $1.0\text{C}$**.

### 0. Automated Sweep Orchestrator (`sweep_const_discharge_three.py`)

* **Subprocess Isolation:** Coordinates sweeps across four SOC intervals using headless execution (`MPLBACKEND="Agg"`).
* **Summary Compilation:** Logs RF/XGB accuracy, surviving bins, and top feature weights to `continuous_discharge_soc_sweep_results.csv`.

### 1. Simulation (`simulate_batteries_const_three.py`)

* **Deterministic Nested Grid:** Evaluates rates via `PREDEFINED_C_RATES = [0.2, 0.5, 1.0]`. For each randomly generated battery configuration (initial SOC, SOH, temperature, parameter set), the exact state is solved across all three rates.
* **Volume Balancing:** Scaled `variations_per_size` from 83 to 28, preserving dataset volume:
  $$\text{Volume} = 3 \text{ sizes} \times 28 \text{ variations} \times 3 \text{ C-rates} = 252 \text{ runs per chemistry (504 total)}$$
* **Run Tracking:** A monotonic `variation_id` counter tracks each run, preventing collision between paired C-rate runs during grouping.
* **Categorical Visual Inspection:** Plot routines render discrete colors ($0.2\text{C}$ green, $0.5\text{C}$ blue, $1.0\text{C}$ red), exposing ohmic shifts directly.

### 2. Feature Engineering (`feature_engineering_const_three.py`)

* **Voltage Discretization:** Maps trajectories into $0.1\text{ V}$ bins between $1.5\text{ V}$ and $4.3\text{ V}$.
* **Filtering:** Savitzky-Golay filtering removes noise explosions, dropping intervals where $\Delta Q \le 10^{-5}\text{ Ah}$.
* **Coverage Threshold:** Enforces `min_chemistry_coverage=0.2` to eliminate single-chemistry feature artifacts.

### 3. Machine Learning Pipeline (`ML_pipeline_const_three.py`)

* **Group Validation:** Uses 5-fold `StratifiedGroupKFold` split on `Battery_ID`.
* **Sanitization:** Drops metadata columns (`C_Rate`, `Current [A]`, `Target_Capacity_Ah`), training models purely on continuous $\mathrm{d}V/\mathrm{d}Q$ bins.
* **Artifact Persistence:** Exports `.joblib` estimators, scalers, encoders, and confusion matrices to `data/const_three_soc_<interval>/models/`.

---

## Experimental Observations: Predefined C-Rates Protocol

* **Discharge Behavior:** LFP maintains its flat $3.2\text{--}3.3\text{ V}$ plateau, while NMC slopes continuously. Discrete C-rates replace continuous scatter with three distinct, parallel polarization bands.
* **$\mathrm{d}V/\mathrm{d}Q$ Signatures:** LFP derivatives concentrate near zero across the plateau window ($3.2\text{ V} \le V \le 3.4\text{ V}$), while NMC maintains steep negative gradients. Eliminating intra-bin current variance sharpens distribution peaks within active bins.

### Results (SOH 50–85%, colsample_bytree=0.8)

| SOC Interval | Top Performer | RF Accuracy | XGB Accuracy | Surviving Bins | Valid Samples (Train / Test) | Runtime |
|---|---|---|---|---|---|---|
| **0.7–1.0** | Random Forest / XGBoost | **100.00%** | **100.00%** | 7 bins (`3.3–3.2` to `2.7–2.6`) | 389 / 97 | 3.5 min |
| **0.5–0.8** | Random Forest / XGBoost | **100.00%** | **100.00%** | 7 bins (same range) | 389 / 97 | 3.6 min |
| **0.3–0.6** | Random Forest | **94.85%** | **92.78%** | 7 bins (same range) | 388 / 97 | 3.6 min |
| **0.1–0.4** | Random Forest | **98.97%** | **94.85%** | 7 bins (same range) | 388 / 97 | 3.6 min |

A full 4-interval sweep completed in approximately 14.3 minutes. In each run, exactly 15 out of 504 solve attempts failed. Unlike the initialization rejections in experiment 06, these failures were caused by immediate solver cutoffs:

```text
Experiment is infeasible: 'event: Minimum voltage [V]' was triggered during 'Discharge at ... A until 1.8 V'.
The returned solution only contains up to step 1 of cycle 1.

These aborts occurred exclusively on NMC cells combining low initial SOC ($0.10\text{--}0.20$), severe degradation ($\text{SOH} \le 0.59$), and cold ambient temperatures ($1.3^\circ\text{C}\text{--}5.7^\circ\text{C}$). High internal resistance causes instantaneous ohmic drop ($IR$) at $t=0^+$, pushing terminal voltage below the $1.8\text{ V}$ cutoff during step 1. Because these runs logged $<15$ time steps, the feature engineering pipeline excluded them automatically (`len(group) < 15`), training models exclusively on complete, physically valid trajectories.```

### High SOC (0.5–0.8)

Distinct electrochemical plateaus produce 100.00% classification accuracy across both Random Forest and XGBoost.

<img src="https://raw.githubusercontent.com/Linafina100/MLResearchInternship/main/experiments/10_constant_current_three/plots/dvdq_profiles_soc_0.5-0.8.png" alt="dV/dQ profile, SOC 0.5-0.8" width="600"/>

*Figure 6: Mean dV/dQ profiles for LFP and NMC at 0.5–0.8 SOC under predefined C-rates.*

<img src="https://raw.githubusercontent.com/Linafina100/MLResearchInternship/main/experiments/10_constant_current_three/plots/ml_eval_plots_soc_0.5-0.8.png" alt="ML evaluation plot, SOC 0.5-0.8" width="600"/>

*Figure 7: Random Forest evaluation panel (Confusion Matrix and Top 10 Feature Importances) for the 0.5–0.8 SOC interval.*

LFP derivatives remain near $0\text{ V/Ah}$, while NMC exhibits continuous negative slopes. Evaluating batteries across structured C-rate steps eliminates load-induced variance, achieving 0 errors across 97 holdout test samples (51 LFP, 46 NMC).

### Low SOC (0.1–0.4)

Despite deep depletion and narrow voltage windows, classification remained robust.

<img src="https://raw.githubusercontent.com/Linafina100/MLResearchInternship/main/experiments/10_constant_current_three/plots/dvdq_profiles_soc_0.1-0.4.png" alt="dV/dQ profile, SOC 0.1-0.4" width="600"/>

*Figure 8: Mean dV/dQ profiles for LFP and NMC at 0.1–0.4 SOC under predefined C-rates.*

<img src="https://raw.githubusercontent.com/Linafina100/MLResearchInternship/main/experiments/10_constant_current_three/plots/ml_eval_plots_soc_0.1-0.4.png" alt="ML evaluation plot, SOC 0.1-0.4" width="600"/>

*Figure 9: Random Forest evaluation panel (Confusion Matrix and Top 10 Feature Importances) for the 0.1–0.4 SOC interval.*

In experiment 06, randomized C-rates degraded accuracy to 90.53% in this interval. Under predefined C-rates, Random Forest achieved 98.97% accuracy (XGBoost: 94.85%). While the voltage span is compressed, categorical separation across discrete rates ($0.2\text{C}$, $0.5\text{C}$, $1.0\text{C}$) preserves distinct curvature between LFP's terminal drop and NMC's slope. Random Forest correctly classified all 51 LFP samples and misidentified only 1 of 46 NMC samples (1 error out of 97 test instances).

---

## Conclusions

* **Diagnostic Voltage Bins:** Across both protocols, primary feature importance concentrates in bins between $2.6\text{ V}$ and $3.3\text{ V}$ (notably `dV_dQ_V_3.3_3.2` and `dV_dQ_V_3.2_3.1`). These windows capture the transition point where LFP's open-circuit plateau separates from NMC's continuous slope.
* **Deterministic vs. Randomized Loads:** While continuous discharge prevents the sampling-resolution failure observed in pulsed protocols, structuring discharge into deterministic steps ($0.2\text{C}$, $0.5\text{C}$, $1.0\text{C}$) reduces intra-bin variance. This provides a clear boost at low SOC ($90.53\% \rightarrow 98.97\%$).
* **Sim-to-Real Considerations:** Classifying synthetic data under low cutoff thresholds ($1.5\text{ V}$ / $1.8\text{ V}$) relies partly on deep-discharge dynamics where SPM assumptions may diverge from real-world degradation (e.g., phase instability or copper dissolution). Evaluating these models against experimental benchmark repositories will test whether these low-voltage derivative differences persist under real operational noise. 

