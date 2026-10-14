Experiments 20 and 21 addressed the main differences between the simulated and real battery data.</p><p>

Earlier simulations crashed at SOH=0.8 because the code scaled down the electrode's physical capacity (Maximum concentration) when simulating aged batteries, but left the starting lithium concentration (Initial concentration) at 100%. This was fixed so that both concentrations match. Together with dense t_interp sampling, this also solved the missing synthetic NMC data in the 2.5-3.0 V range at SOH=0.8.

The original adaptive solver decides at which time stamps it needs to solve the differential equations efficiently. Normally, this is a good thing so that thousands of data points are not saved when the solution is changing slowly. However, the solver was leaving gaps where the real use case needs more data. Therefore, using t_interp provided regular sampling throughout the discharge and produced sufficient data points across the full 2.5-3.0 V range.

To make this dense sampling work without crashing the simulator at the very end, a custom function is used. It runs the simulation twice: first normally to find the exact time the battery dies, and then a second time with dense sampling that stops just before the end. Finally, it stitches the two curves together to get a smooth, high-resolution result without errors.

However, the simulated dV/dQ values were still 3–6 times larger than the real values.</p><p>Per battery normalization was tested but did not improve sim to real transfer. The apparent improvement in raw accuracy was caused by the imbalanced test set, while balanced accuracy remained at or below chance.</p><p>The source of the dV/dQ mismatch was then investigated. For NMC, reducing positive particle diffusivity by a factor of 10 gave a much better match for the Chen2020 and OKane2022 parameter sets. Mohtat2020 did not respond to this change and was excluded from the final NMC pool.</p><p>The NMC diffusivity adjustment gave <strong>82.92% balanced accuracy with Random Forest</strong>, while XGBoost remained close to chance at 52.60%.</p><p>

For LFP, changing particle diffusivity did not affect the dV/dQ mismatch, suggesting that the difference came from the OCP function instead. The LFP model has a steep OCP tail towards the end of the stoichiometry range, which contributed to the higher synthetic dV/dQ values.

The tail was adjusted by changing the rate constant in the OCP function from the original value of `-30`. Several values were tested, and `-3` gave the closest match to the real LFP data by spreading the voltage change over a wider stoichiometry range. The deepest voltage bin showed a particularly good match, although some shallower bins were still 1.7–2 times larger than the real values.

The value `-3` was therefore used in the final simulations. This is an empirical calibration rather than a validated physical parameter estimate.
</p><p>Combining the NMC diffusivity adjustment with the LFP OCP adjustment substantially improved sim to real transfer:</p>
Model | Balanced accuracy
-- | --
Random Forest | 90.55%
XGBoost | 97.21%

<p>Both models showed good recall for LFP and NMC, indicating that the improvement was not caused by class imbalance.</p><p>Overall, these experiments show that adjusting the simulation parameters at the source can substantially improve sim to real transfer. However, the adjustments are empirical calibrations rather than validated first principles parameter estimates. Mohtat2020 remains unresolved, and the dV/dQ match is still imperfect across individual voltage bins.</p></body></html>