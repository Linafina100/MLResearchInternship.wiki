Because of differences in testing protocols and curve shape mismatches, the next aim was to optimize the results just focusing on the largest dataset EMPA. This optimization was made through 7 experiments listed below.

### 01_baseline_carryover
The start clean, the baseline was corresponding to _experiments/22_29_sim_to_real_validation/23_empa_soc_sweep_. The baseline megred three branches that improved the optimized the runtime by parallelizing the working processes. It trains one Random Forest and one XGBoost classifier on the synthetic SOC 0.5–1.0 range, evaluated per-bucket against real EMPA cycles truncated to the same 12 Initial_SOC points. XGBoost achieves 95.7–99.9% balanced accuracy from SOC 1.0 down to 0.2, then collapses to chance at 0.15 and below. Random Forest is chance-level (majority-class prediction, always NMC) at every SOC point tested.

### 02_negative_electrode_balance
Targets the LFP OCP calibration gap identified in attempt 01 by rebalancing the negative electrode's lithium concentration (Maximum/Initial concentration in negative electrode, both scaled) by a factor of 0.7, applied LFP-only. XGBoost's working SOC range extends one step lower, to 0.15 (from 0.2), staying 95.7–99.9% elsewhere. Random Forest partially recovers at the top of the sweep (SOC 1.0/0.9: 99.87%, up from chance) but remains chance-level at SOC 0.8 and below. Both models still collapse below SOC 0.1. This was a real but incomplete fix.

### 03_tuned_negative_electrode_factor
Sweeps the negative-electrode capacity factor (0.4–0.8) against this pipeline's own synthetic-vs-real calibration gap, rather than assuming attempt 02's borrowed 0.7 was optimal. Finds 0.45–0.47 fits real LFP dV/dQ magnitude noticeably better. Random Forest partially recovers at SOC=0.8 (LFP recall 0.000 → 0.281), a modest gain. XGBoost is essentially unchanged, already saturated across SOC 1.0–0.15 under the looser factor — no further SOC-range extension results. Concludes this physic calibration is not enough. A feature-representation fix is the suggested next step rather than further electrode-parameter tuning.

### 04_ratio_to_median_features
Introduces ratio-to-median scale-invariant features: each dV/dQ voltage bin is divided by that same battery's own median dV/dQ across its observed bins, instead of absolute magnitude, layered on attempt 03's synthetic data. Result is mixed: Random Forest regresses to chance at every SOC point where attempt 03's RF had been working (1.0/0.9/0.8). XGBoost, however, breaks through at the campaign's most extreme SOC point: Initial_SOC=0.05 balanced accuracy jumps from chance to 81.81% (LFP recall 0.000 → 1.000). A later head-to-head check confirms XGBoost dominates regardless of feature set, ruling out a proposed RF/XGBoost hybrid.

### 05_stable_median_reference
At Initial_SOC = 0.1, the model initially performed poorly because the ratio to median transformation calculated the median using different voltage bins depending on how far the battery had discharged. For example, real LFP data covered the 3.2–3.1 V bin at SOC 0.1, but not at SOC 0.05. This meant that the normalization was affected by which bins were available, rather than only by differences between batteries. To solve this, the median was calculated using a fixed set of voltage bins between 2.6 and 3.1 V. This made the normalization more consistent across SOC levels and increased balanced accuracy at Initial_SOC = 0.1 to 95.17%, the largest single improvement in the experiment series. However, performance decreased slightly at SOC 0.3, 0.2, and 0.15, reaching 96–99%, while accuracy at SOC 0.05 dropped to 79.84%.

### 06_pooled_model_full_soc_range
Abandons per-SOC specialization entirely, reframing the goal as one model robust to any unknown test-time SOC rather than per-bucket accuracy maximization. Replaces the rest-initialized synthetic generator (Initial_SOC>=0.5 floor) with continuous-discharge-truncation: each synthetic cell is simulated as one full discharge, then sliced into all 12 target SOC points, yielding a genuinely full-range (0.05–1.0) pooled training set. Trains ONE Random Forest and ONE XGBoost on the combined set. Random Forest's earlier collapse is fixed completely (96.88–98.47%, matching XGBoost's 97.19–99.08%), confirming it was a per-SOC-specialization training-set-size artifact, not an RF or data problem. Accuracy-vs-SOC is now flat, with no low-SOC cliff.

<img width="1200" alt="image" src="https://github.com/user-attachments/assets/258867fc-c926-4409-86a7-29347de3beb1" />

### 07_mlp_rbf_comparison
Reuses attempt 06's pipeline and data unchanged, adding a Multi-Layer Perceptron and an RBF-kernel SVM alongside Random Forest and XGBoost, to test whether the pooled full-range result generalizes beyond tree-based ensembles. MLP matches RF/XGBoost closely (97.11–99.12% balanced accuracy, same flat SOC curve, no hyperparameter tuning). The RBF SVM works but trails by a consistent 3–7 points (91.90–95.69%), not degenerate, just a weaker untuned baseline. Confirms attempt 06's result isn't tree-ensemble-specific.

<img width="1200" alt="image" src="https://github.com/user-attachments/assets/34e7ca27-b5ee-4189-843e-a3fd7c71b4f3" />


