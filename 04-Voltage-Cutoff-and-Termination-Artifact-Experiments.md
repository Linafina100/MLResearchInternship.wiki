Experiments 11–15 investigated unexpectedly high classification accuracy at low SOC and whether it was caused by the voltage cutoff rather than genuine differences between LFP and NMC batteries.

### Main findings

* **Experiment 11:** Comparing the original and lower voltage cutoffs showed that the high accuracy at low SOC was mainly caused by an artifact at the voltage cutoff. PyBaMM's event triggered termination creates an unusually large final discharge step, which produces very large dV/dQ values near the cutoff.
* **Experiment 12:** Removing bins close to the voltage cutoffs reduced the SOC 0.1–0.4 accuracy from **94.74% to 73.68% (RF)** and **75.79% (XGB)**. The other SOC intervals were largely unaffected.
* **Experiment 13:** Increasing the simulation sampling frequency did **not** solve the problem. Instead, the final dV/dQ artifact became larger with finer sampling, so this approach was discarded.
* **Experiment 14:** A more targeted fix was introduced by removing only the final dV/dQ transition from each battery before binning. This produced the same results as experiment 12 while avoiding cutoff specific settings, making it the preferred approach.
* **Experiment 15:** Hyperparameter tuning on the corrected SOC 0.1–0.4 dataset improved both models to **80% test accuracy**, compared with 73.68% for RF and 75.79% for XGB before tuning. However, the improvement was modest and the original 94.74% accuracy was not recovered.

### Overall conclusion

The experiments showed that part of the high low SOC accuracy was caused by a **PyBaMM termination artifact rather than genuine electrochemical signal**. The artifact was particularly important for SOC 0.1–0.4, where removing it reduced accuracy by around 20 percentage points.

The `exclude_final_transition` approach is currently the preferred correction because it removes the problematic transition directly without depending on specific voltage cutoffs. After correction and hyperparameter tuning, the SOC 0.1–0.4 result reached **80% test accuracy**, providing a more realistic estimate of the model's performance.