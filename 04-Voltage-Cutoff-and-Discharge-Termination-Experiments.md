In experiments/11_15_termination_artifact_investigation and Stage 1 of experiments/32_fixed_voltage_cutoff_soc_sweep investigated how voltage cutoffs and simulation termination affect the extracted dV/dQ features and battery chemistry classification. The aim was to determine whether unexpectedly high accuracy at low SOC was caused by termination artifacts and whether using a common voltage cutoff could improve consistency across datasets.

### Main findings

* **experiments/11_15_termination_artifact_investigation/11_voltage_cutoff_comparison:** Comparing different voltage cutoffs showed that the unexpectedly high accuracy at low SOC was largely caused by a termination artifact. When PyBaMM stops a simulation at the voltage limit, the final discharge step can become unusually large, producing extreme dV/dQ values near the cutoff.

* **experiments/11_15_termination_artifact_investigation/12_exclude_termination_artifact_bins:** Removing voltage bins close to the cutoff reduced accuracy in the SOC 0.1–0.4 range from 94.74% to 73.68% for Random Forest (RF) and 75.79% for XGBoost (XGB). Other SOC intervals were largely unaffected.

* **experiments/11_15_termination_artifact_investigation/13_finer_discharge_sampling:** Increasing the simulation sampling frequency did not solve the problem. Instead, the final dV/dQ artifact became larger with finer sampling, so this approach was discarded.

* **experiments/11_15_termination_artifact_investigation/14_exclude_final_transition:** A more targeted correction removed the final dV/dQ transition from each battery before binning. This produced the same results as experiment 12 without requiring cutoff specific settings, making it the preferred approach.

* **experiments/11_15_termination_artifact_investigation/15_tune_hyperparameters_low_soc:** Tuning both models on the corrected SOC 0.1–0.4 dataset improved test accuracy to 80% for both RF and XGB. However, neither model recovered the original 94.74% accuracy, suggesting that the initial result had been partly inflated by the termination artifact.

* **experiments/32_fixed_voltage_cutoff_soc_sweep, Stage 1: Fixed vs. natural voltage cutoffs.** A universal 2.5 V cutoff was tested to standardize the end of discharge across datasets. However, this restricted the usable voltage-bin feature space to only 7–8 bins and reduced classification performance compared with using the natural voltage cutoffs. The fixed cutoff was therefore abandoned in favor of preserving the naturally available voltage range.

### Overall conclusion

These experiments showed that voltage cutoff handling affects both the reliability of extracted features and classification performance. PyBaMM's termination artifact contributed to the unexpectedly high accuracy at low SOC, while removing the final dV/dQ transition provided a targeted correction without relying on specific cutoff settings. Separately, imposing a universal 2.5 V cutoff restricted the available feature space and reduced performance compared with using natural voltage cutoffs.

The preferred approach is therefore to **preserve the natural voltage range of each dataset while removing the final dV/dQ transition before feature binning**. After correction and hyperparameter tuning, both RF and XGB achieved 80% test accuracy in the SOC 0.1–0.4 range, providing a more realistic estimate of classification performance.