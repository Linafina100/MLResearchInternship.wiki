Experiments 20, _experiments/20_21_diffusivity_ocp_tuning/20_nmc_diffusivity_tuning_ and 21 _experiments/20_21_diffusivity_ocp_tuning/21_lfp_diffusivity_tuning_ investigated the main differences between simulated and real battery data. Experiment 32, _experiments/32_fixed_voltage_cutoff_soc_sweep_ built on this work to address remaining mismatches, improve low SOC classification, and increase robustness across datasets.

### Main findings

* **Simulation stability and voltage coverage (Experiments 20–21).** Earlier simulations crashed at SOH = 0.8 because the code reduced the electrode's maximum concentration to represent ageing but left the initial lithium concentration unchanged. Correcting both concentrations resolved the issue. Combined with dense `t_interp` sampling, this also filled gaps in synthetic NMC data between 2.5 and 3.0 V.
  
  The adaptive solver did not always provide enough data points across this voltage range. A custom function therefore ran the simulation twice: first to determine when the battery reached its voltage limit, then with dense sampling up to just before termination. The curves were stitched together to produce a smooth, high resolution result without simulation errors.

* **NMC calibration (Experiments 20–21).** Simulated dV/dQ values were still 3–6 times larger than real values. Per battery normalization did not improve sim to real transfer; the apparent improvement in raw accuracy was caused by class imbalance, while balanced accuracy remained at or below chance. Reducing positive particle diffusivity by a factor of 10 improved the match for the Chen2020 and OKane2022 parameter sets. Mohtat2020 did not respond and was excluded from the final NMC pool. The calibrated NMC simulations achieved 82.92% balanced accuracy with Random Forest, while XGBoost remained close to chance at 52.60%.

* **LFP calibration (Experiments 20–21).** Changing particle diffusivity did not resolve the LFP mismatch, suggesting that the main difference came from the open circuit potential (OCP) function. Adjusting the OCP tail rate constant from `-30` to `-3` spread the voltage change over a wider stoichiometry range and improved the match with real LFP data. The deepest voltage bin matched particularly well, although some shallower bins remained 1.7–2 times larger than the real values. The value `-3` was selected as an empirical calibration rather than a validated physical parameter estimate.

* **Combined calibration (Experiment 21).** Combining the NMC diffusivity adjustment with the LFP OCP adjustment substantially improved sim to real transfer.

  | Model | Balanced accuracy |
  |---|---|
  | Random Forest | 90.55% |
  | XGBoost | 97.21% |

  Both models achieved good recall for LFP and NMC, indicating that the improvement was not simply caused by class imbalance.

* **LFP negative electrode capacity balance (Experiment 32, Stage 3).** Despite the earlier calibration, a mismatch between synthetic and real EMPA LFP discharge curves caused classification performance to collapse at SOC 0.4 and below. Adjusting the negative electrode capacity balance by a factor of 0.7 aligned the simulated voltage curve more closely with real EMPA cells. Accuracy at SOC 0.4 and 0.3 increased from near chance to approximately 99%. However, the same adjustment reduced performance on exp07 at higher and intermediate SOC, showing that one calibration could not perfectly reproduce the different discharge curve shapes across datasets.

* **Scale invariant features (Experiment 32, Stage 4).** To address differences in absolute battery capacity across datasets, a ratio to median transformation was applied to make features less dependent on absolute dV/dQ magnitude. Combined with a fixed per chemistry coverage filter, this improved balanced accuracy on both EMPA and exp07 to approximately 97–100% from full charge down to SOC 0.5. SNL was excluded because its remaining mismatch involved discharge curve shape rather than feature scale.

### Overall conclusion

Experiments 20 and 21 improved simulation stability, voltage coverage, and the agreement between simulated and real dV/dQ features through physics based calibration. Experiment 32 extended this work by addressing remaining low SOC mismatches and differences between datasets.

The negative electrode capacity adjustment resolved the low SOC performance drop for EMPA, while scale invariant features improved transfer across EMPA and exp07. However, a calibration that benefits one dataset may reduce performance on another. The parameter adjustments remain empirical calibrations rather than validated physical estimates, and agreement between simulated and real data is not yet consistent across all datasets and voltage ranges.