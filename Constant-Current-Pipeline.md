# Continuous Constant-Current Discharge Architecture

## Introduction
Our initial workflow evaluated pulsed discharge protocols—discharging cells for 30 minutes followed by a 1-hour relaxation period, repeated across 5, 10, 15, 20, and 25 step sequences to reproduce the methodology of Wett et al. (2024). However, open-source experimental battery repositories lack comparable pulse-relaxation profiles, typically recording continuous constant-current (CC) discharge routines instead. To facilitate robust sim-to-real transfer, the pipeline was transitioned to continuous CC discharge.

Five different experiments were tested.

**03_continuous_discharge_soc_sweep: Continuous discharge + SOC sweep**

This experiment replaced that the pulse protocol with a continuous constant-current discharge (fixed 0.6C, no rests) and re-ran the same 4-interval SOC-availability sweep (0.7-1.0, 0.5-0.8, 0.3-0.6, 0.1-0.4). It also changed how dV/dQ is computed: since there are no pulse boundaries to anchor on, it's computed between every consecutive raw sample instead.

**04_pulse_variable_discharge_soc_sweep: Pulse protocol with randomized discharge rate**

This expiriment uses pulse protocol, but instead of a fixed pulse current, each battery draws its own random C-rate (0.1C–0.5C). This nearly destroyed the signal — only the highest-SOC interval (0.7-1.0) kept any usable bin (81.6%); the other three intervals had zero surviving bins. The root cause (confirmed via diagnostics, not just hypothesized): the pulse protocol only samples voltage once per pulse. At higher current, each pulse covers more capacity, so consecutive samples land farther apart in voltage — a fixed 0.1V bin increasingly falls between two samples rather than catching one. This is a sampling-resolution problem, and it gets worse as C-rate increases.

**05_bin_interpolation_fix: Bin-interpolation fix (attempted fix for 04)**

Proposed fix for 04's sampling-resolution problem: instead of assigning a pulse's dV/dQ value to only the bin its ending voltage lands in, assign that value to every bin the pulse's voltage span crosses (interpolation). Re-ran feature engineering + ML on 04's existing raw data, no new simulation. Unfortunately teh fix didn't work and made things worse. It confirmed coverage genuinely improves in previously-skipped bins, but couldn't rescue the two fully-collapsed intervals, because their real problem was chemistries never overlapping in voltage range at all.

**06_cont_random_discharge_soc_sweep: Continuous discharge + randomized C-rate + lower cutoffs**

Took the continuous-discharge protocol from 03 and made discharge rate a per-battery random draw too (0.2C–1.0C, wider range than 04's pulse version), plus simultaneously lowered the voltage cutoffs (LFP 1.8V→1.5V, NMC 2.3V→1.8V. Unlike 04's near-total collapse, this held up well — 89-99% accuracy across all 4 intervals, 6-8 surviving bins each. The reasoning given: continuous discharge doesn't have 04's sampling-resolution problem, since PyBaMM's adaptive solver samples the whole trace finely regardless of current, so randomizing C-rate on top of continuous discharge doesn't reproduce the same collapse it caused on top of pulse discharge.

**10_constant_current_three: Continous discharge + three predetermined C-rates**

Took the continous-discharfe protocol from 06 and made the discharge rate to be of a predefined size (0.2, 0.5 or 1C). Results 

The following method and results are from the experiment 06_cont_random_discharge_soc_sweep and 10_constant_current_three.

---

## General Architectural Changes & Design Decisions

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

## Experimental Observations: Randomized C-Rate Protocol

* **Discharge Behavior:** LFP exhibits an extensive flat voltage plateau near $3.2\text{--}3.3\text{ V}$, whereas NMC maintains a steady slope across its discharge trajectory. Increased C-rates introduce visible vertical offsets ($IR$ drop) without altering intrinsic phase-change slopes.
* **$\mathrm{d}V/\mathrm{d}Q$ Signatures:** LFP features cluster near zero across the plateau region ($3.2\text{ V} \le V \le 3.4\text{ V}$), while NMC maintains negative differential gradients throughout active discharge.

## Results (post-fix, SOH 50-85%, colsample_bytree=0.8)

| SOC Interval | RF Accuracy | XGB Accuracy | Surviving Bins | Runtime |
|---|---|---|---|---|
| 0.7-1.0 | 96.91% | 96.91% | 8 bins (`3.4-3.3` down to `2.7-2.6`) | 1.2 min |
| 0.5-0.8 | 98.96% | 98.96% | 8 bins (same range) | 1.2 min |
| 0.3-0.6 | 97.89% | 98.95% | 7 bins (`3.3-3.2` down to `2.7-2.6`) | 1.2 min |
| 0.1-0.4 | 89.47% | 90.53% | 6 bins (`3.2-3.1` down to `2.7-2.6`) | 1.2 min |

A full simulation sweep covering all four SOC intervals took approximately 4.8 minutes to complete. During the simulation, 13 out of 498 battery configurations consistently failed to solve. These failures were identical across every run: they were all NMC batteries, and they all crashed with the PyBaMM error: ValueError: Q_Li=... is outside the range of possible values. This happens because a high amount of random noise was injected into our parameters (temperature, capacity, and resistance). Occasionally, this creates a combination of parameters that is electrochemically impossible, causing PyBaMM to reject the battery during the initial setup phase. Because the battery fails to build in the software, it crashes before the actual discharge test even begins.Therefore, rather than trying to artificially fix or guess the missing data (imputation), the pipeline is designed to strictly exclude these failed runs. They are dropped entirely, ensuring that our machine learning models are only trained on complete, physically valid battery data.

In the first tests with constant discharge (no pulses), only batteries that were in relatively good condition (State of Health between 60% and 85%) were simulated. Under those conditions, the model's accuracy was very high, scoring between 96% and 100% across all intervals. However, when the tests were expanded to include much older, heavily degraded batteries, the accuracy dropped slightly. This drop is completely expected and makes physical sense. As batteries degrade over time, their unique discharge patterns (dV/dQ signatures) begin to change and look more alike. Because the signals from old LFP and old NMC batteries overlap more, it simply becomes harder for the machine learning model to tell them apart.

When evaluating the machine learning pipeline, a difference in how easily the models could separate LFP and NMC chemistries depending on the initial State of Charge (SOC) was observed. Below, the best-performing interval is compared against the worst-performing interval.

### The Easy Case: High SOC (0.5–0.8)

In the upper-middle regions of the discharge curve, the two chemistries exhibit fundamentally different electrochemical behaviors, making classification highly accurate (98.96%).

<img src="https://raw.githubusercontent.com/Linafina100/MLResearchInternship/main/experiments/06_cont_random_discharge_soc_sweep/plots/dvdq_profiles_soc_0.5-0.8.png" alt="dV/dQ profiles, SOC 0.5-0.8" width="600"/>

*Figure 1: Mean dV/dQ profiles for LFP and NMC at 0.5-0.8 SOC. The shaded regions represent variance across the simulated batteries.*

<img src="https://raw.githubusercontent.com/Linafina100/MLResearchInternship/main/experiments/06_cont_random_discharge_soc_sweep/plots/ml_eval_plots_soc_0.5-0.8.png" alt="ML evaluation, SOC 0.5-0.8" width="600"/>

*Figure 2: XGBoost evaluation panel (Confusion Matrix and Top 10 Feature Importances) for the 0.5-0.8 SOC interval.*

In Figure 1, this *dV/dQ* profile plot clearly shows what the machine learning model is "looking at". LFP (blue) sits on a long, flat voltage plateau, resulting in a mean *dV/dQ* profile that stays very close to 0 V/Ah. In contrast, NMC (orange) slopes continuously, meaning its voltage drops steadily as capacity is drained, pushing its *dV/dQ* profile sharply downward.

Because this mathematical separation is so clean, the Random Forest model is able to rely almost entirely on a single voltage bin (`dV_dQ_V_3.3_3.2`, taking 41% of the feature importance) to achieve near-perfect classification, misclassifying only 1 out of 96 samples, seen in Figure 2.

### The Hard Case: Low SOC (0.1–0.4)

When batteries arrive heavily discharged, the classification task becomes significantly harder. The accuracy in the 0.1–0.4 SOC interval dropped to 90.53%, which is the lowest across our sweep.

<img src="https://raw.githubusercontent.com/Linafina100/MLResearchInternship/main/experiments/06_cont_random_discharge_soc_sweep/plots/discharge_curves_soc_0.1-0.4.png" alt="Discharge curves, SOC 0.1-0.4" width="600"/>

*Figure 3: Raw continuous discharge curves at 0.1-0.4 SOC. The physical voltage profiles of the two chemistries begin to overlap significantly at deep discharge depths.*

<img src="https://raw.githubusercontent.com/Linafina100/MLResearchInternship/main/experiments/06_cont_random_discharge_soc_sweep/plots/ml_eval_plots_soc_0.1-0.4.png" alt="ML evaluation, SOC 0.1-0.4" width="600"/>

*Figure 4: dV/dQ profiles at 0.1-0.4 SOC.*

<img src="https://raw.githubusercontent.com/Linafina100/MLResearchInternship/main/experiments/06_cont_random_discharge_soc_sweep/plots/ml_eval_plots_soc_0.1-0.4.png" alt="ML evaluation, SOC 0.1-0.4" width="600"/>

*Figure 5: XGBoost evaluation panel (Confusion Matrix and Top 10 Feature Importances) for the 0.1-0.4 SOC interval.*

At the lowest and hardest interval the accuracy is just 90.53%. The raw discharge curves cover a much narrower capacity range (SOC 0.1-0.4 is a smaller slice of each battery's discharge), but the same LFP-plateau/NMC-slope shape is still visible. In Figure 3, NMC's mean profile now sits around -28 V/Ah for every bin instead of trending down from near 0, this window only samples the already-steep part of NMC's curve. LFP has picked up a real slope of its own, from -2 to -8 V/Ah. However, the high variance among individual cells causes their statistical distributions to overlap to a higher extent, which shows up as the most classifier errors of the sweep: XGBoost misread 4 LFP cells as NMC and 5 NMC cells as LFP (9 of 95 test samples), also its most balanced importance distribution (dV_dQ_V_3.2_3.1 at 37%, five other bins in the 7-18% range).

---

## Pipeline Workflow: Predefined C-Rates Protocol

Following initial experiments with continuous uniform C-rate sampling ($0.2\text{C}$–$1.0\text{C}$), we transitioned to evaluating a deterministic benchmark grid across three discrete discharge rates: **$0.2\text{C}$, $0.5\text{C}$, and $1.0\text{C}$**. 

This protocol isolates operational load variance from electrochemical aging kinetics, verifying whether deterministic polarization steps enhance or hinder classifier separation across partial SOC regimes.

### 0. Automated Sweep Orchestrator (`sweep_const_discharge_three.py`)

* **Subprocess Isolation:** Automates sweeps across the four SOC operating windows (`1.0–0.7`, `0.8–0.5`, `0.6–0.3`, `0.4–0.1`) using a non-interactive backend (`MPLBACKEND="Agg"`) to prevent memory leaks and UI thread blocking.
* **Metrics Compilation:** Collects RF/XGB validation accuracies, active bin counts, and top-weighted feature columns across all slices, appending summary rows into `continuous_discharge_soc_sweep_results.csv`.

### 1. Simulation (`simulate_batteries_const_three.py`)

The primary architectural update replaces the pseudo-random C-rate sampler with an exhaustive nested grid:

* **Deterministic Nested Loop:** Rather than sampling `c_rate = random.uniform(0.2, 1.0)`, rates are locked to `PREDEFINED_C_RATES = [0.2, 0.5, 1.0]`. For each unique randomly generated cell condition (initial SOC, SOH degradation, ambient temperature, and NMC parameter set), the exact same battery state is discharged across all three C-rates.
* **Dataset Balancing:** To maintain equivalent statistical volume (~250 curves per chemistry) without prolonging PyBaMM execution times, `variations_per_size` was scaled down from 83 to 28:
  $$\text{Dataset Volume} = 3 \text{ cell sizes} \times 28 \text{ variations} \times 3 \text{ C-rates} = 252 \text{ runs per chemistry (504 total)}$$

* **Monotonic Run Tracking (`variation_id`):** A global increment counter assigns distinct IDs to every discharge trajectory, preventing paired C-rate runs from collapsing during grouping stages.
* **Categorical Visual Inspection:** The dual-panel overview plot's right panel was adapted from a continuous viridis colormap to discrete categorical traces (Green = $0.2\text{C}$, Blue = $0.5\text{C}$, Red = $1.0\text{C}$) with explicit legend handles, making ohmic ($IR$) polarization shifts directly inspectable across rates.


### 2. Feature Engineering (`feature_engineering_const_three.py`)

* **Uniform Voltage Grid:** Bins continuous discharge trajectories into uniform $0.1\text{ V}$ increments between $1.5\text{ V}$ and $4.3\text{ V}$.
* **Noise Filtering:** Applies a Savitzky-Golay filter (window length $\le 21$, 2nd-order polynomial) to prevent $\mathrm{d}V/\mathrm{d}Q$ divergence, filtering static intervals where $\Delta Q \le 10^{-5}\text{ Ah}$.
* **Mutual Chemistry Coverage:** Drops voltage bins failing a mutual threshold (`min_chemistry_coverage=0.2`), preventing median imputation from injecting artificial predictive shortcuts into single-chemistry bins.


### 3. Machine Learning Pipeline (`ML_pipeline_const_three.py`)

* **Leakage-Free Validation:** Evaluates `RandomForestClassifier` and `XGBClassifier` using 5-fold `StratifiedGroupKFold` split on `Battery_ID` to prevent intra-battery time-series leakage.
* **Feature Sanitization:** Drops all cell metadata (including `C_Rate`, `Current [A]`, and `Target_Capacity_Ah`), restricting training purely to active $\mathrm{d}V/\mathrm{d}Q$ voltage bins.
* **Artifact Storage:** Persists trained model files (`.joblib`), encoders, scalers, and diagnostic figures (confusion matrix and feature importance rankings) to `data/const_three_soc_<interval>/models/`.




---

## Experimental Observations: Predefined C-rates Protocol 
* **Discharge Behavior:** LFP preserves its characteristic flat open-circuit voltage plateau near $3.2\text{--}3.3\text{ V}$, contrasted against NMC's continuous downward slope throughout discharge. With discrete C-rates ($0.2\text{C}$, $0.5\text{C}$, and $1.0\text{C}$), polarization shifts appear as three distinct, parallel voltage offsets for each unique cell state rather than a continuous scatter band.
* **$\mathrm{d}V/\mathrm{d}Q$ Signatures:** LFP derivatives cluster near zero across the plateau window ($3.2\text{ V} \le V \le 3.4\text{ V}$), whereas NMC retains steep negative differential values. The discrete kinetic steps eliminate random intra-bin variance, producing sharper, more separable distribution modes across active voltage bins.

## Results (SOH 50-85%, colsample_bytree=0.8)

| SOC Interval | Top Performer | RF Accuracy | XGB Accuracy | Surviving Bins | Valid Samples (Train / Test) | Runtime |
|---|---|---|---|---|---|---|
| **0.7–1.0** | Random Forest / XGBoost | **100.00%** | **100.00%** | 7 bins | 389 / 97 | 3.5 min |
| **0.5–0.8** | Random Forest / XGBoost | **100.00%** | **100.00%** | 7 bins | 389 / 97 | 3.6 min |
| **0.3–0.6** | Random Forest | **94.85%** | – | 7 bins | 388 / 97 | 3.6 min |
| **0.1–0.4** | Random Forest | **98.97%** | 94.85% | 7 bins | 388 / 97 | 3.6 min |

A full simulation sweep covering all four SOC intervals took approximately 14.3 minutes to complete. During the simulations, exactly 15 out of 504 solve attempts consistently failed in each batch execution. Unlike experiment 06 where failures stemmed from parameter setup rejections, these failures were caused by immediate solver termination: `Experiment is infeasible: 'event: Minimum voltage [V]' was triggered during 'Discharge at ... A until 1.8 V'. The returned solution only contains up to step 1 of cycle 1.` This happens because specific NMC configurations combine low initial SOC ($0.10\text{--}0.20$), severe degradation (SOH down to $0.50$), and near-freezing ambient temperatures ($1.3^\circ\text{C}\text{--}5.7^\circ\text{C}$). Under these extreme conditions, the initial ohmic drop ($IR$) at $t=0^+$ instantly depresses terminal voltage below the $1.8\text{ V}$ boundary at step 1. Because these aborted runs contain fewer than 15 time steps, they are automatically dropped during feature extraction, ensuring models are trained exclusively on complete, physically valid discharge curves.

Compared to the randomized C-rate sweep in experiment 06, fixing the discharge rates to deterministic levels ($0.2\text{C}$, $0.5\text{C}$, $1.0\text{C}$) produced higher and more resilient classification metrics. Rather than having models struggle with randomized operational currents smeared across cell degradation states, testing identical cells deterministically across three discrete loads allows the tree-based ensembles to resolve kinetic polarization offsets cleanly.


### High SOC (0.5–0.8)

In the upper-middle operating region, the two chemistries exhibit completely distinct voltage gradients, resulting in flawless classification (100.00% across both Random Forest and XGBoost).


<img src="https://raw.githubusercontent.com/Linafina100/MLResearchInternship/main/experiments/10_constant_current_three/plots/dvdq_profiles_soc_0.5-0.8.png" alt="dV/dQ profile, SOC 0.5-0.8" width="600"/>

*Figure 6: Mean dV/dQ profiles for LFP and NMC at 0.5-0.8 SOC under predefined C-rates.*

In Figure 6, the *dV/dQ* profile plot demonstrates why classification is mathematically trivial in this regime. LFP sits directly on its core plateau, holding its mean derivative flat at $0\text{ V/Ah}$, while NMC maintains a sustained downward slope.

<img src="https://raw.githubusercontent.com/Linafina100/MLResearchInternship/main/experiments/10_constant_current_three/plots/ml_eval_plots_soc_0.5-0.8.png" alt="ML evalutaion plot, SOC 0.5-0.8" width="600"/>

*Figure 7: Random Forest evaluation panel (Confusion Matrix and Top 10 Feature Importances) for the 0.5-0.8 SOC interval.*

 
Because the discrete C-rates avoid blurring the derivative values across intermediate loads, the feature distributions do not overlap. In Figure 7, the confusion matrix shows 0 misclassifications out of 97 holdout test samples (51 LFP and 46 NMC), achieving perfect $1.00$ precision and recall across both classes.

### Low SOC (0.1-0.4)

When discharge curves initiate at deep depletion, the voltage traces cover a narrower window and kinetic polarization pushes terminal voltages closer to the lower cutoffs. However, the models remained remarkably robust, reaching 98.97% accuracy.

<img src="https://raw.githubusercontent.com/Linafina100/MLResearchInternship/main/experiments/10_constant_current_three/plots/dvdq_profiles_soc_0.1-0.4.png" alt="dV/dQ profile, SOC 0.1-0.4" width="600"/>

*Figure 8: Mean dV/dQ profiles for LFP and NMC at 0.1-0.4 SOC under predefined C-rates.*

<img src="https://raw.githubusercontent.com/Linafina100/MLResearchInternship/main/experiments/10_constant_current_three/plots/ml_eval_plots_soc_0.1-0.4.png" alt="ML evalutaion plot, SOC 0.1-0.4" width="600"/>

*Figure 9: Random Forest evaluation panel (Confusion Matrix and Top 10 Feature Importances) for the 0.1-0.4 SOC interval.*

In experiment 06, randomized C-rates degraded accuracy in this low-SOC slice to 90.53%. In contrast, under deterministic C-rates, Random Forest maintained 98.97% accuracy (and XGBoost reached 94.85%). While the raw trajectories in Figure 8 span a limited capacity domain, the categorical separation between $0.2\text{C}$, $0.5\text{C}$, and $1.0\text{C}$ reveals that LFP's rapid plunge toward $1.5\text{ V}$ retains a different curvature than NMC's terminal slope toward $1.8\text{ V}$. As shown in Figure 9, Random Forest correctly identified all 51 LFP test instances and misread only a single NMC battery out of 46 (1 error out of 97 test samples).