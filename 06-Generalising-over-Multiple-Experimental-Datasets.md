So far, all sim-to-real experiments (07, 16–21) have trained on synthetic PyBaMM data and been tested on the same small real dataset: 1 LFP and 3 NMC cells. The two calibration constants behind the best result in experiment 21 were also tuned directly to this dataset. This raises an important question: **do these settings generalize to other real datasets, or are they overfit to this specific dataset?**

Experiment 32, _experiments/32_fixed_voltage_cutoff_soc_sweep_ tests that question by keeping the same trained pipeline and synthetic data, without resimulation, and evaluating it on completely independent real datasets. The first dataset used was the **EMPA dataset**, which contains 199 real coin cells (167 NMC, 32 LFP) from a different laboratory and cell format than the original dataset.

### EMPA dataset and preprocessing

The EMPA dataset differs from the synthetic assumptions in two main ways. All cells were tested at 25°C, which is within the synthetic 15–35°C range, while the C-rate varies between cells (approximately 0.07–1.3C). No cells reach SOH = 0.8 at the synthetic 0.1–0.2C range. Therefore, the real test set is matched on SOH = 0.8 only, while using the actual C-rate range.

The raw EMPA files required preprocessing with `build_real_empa_dataset.py`. For each chemistry, the script uses the corresponding metadata, reads the parquet file, extracts the discharge phase of each cycle, and calculates discharge capacity by cumulative trapezoidal integration of `|current|` over time. Beginning-of-life (BOL) capacity is defined as the maximum discharge capacity over the first 10 cycles, and SOH is calculated as:

`SOH(cycle) = capacity(cycle) / BOL capacity`

Three data-quality issues were identified and fixed:

* **False discharge segments:** Long, low-voltage rest periods were incorrectly identified as discharges.
* **Real data being dropped:** The fixed `dQ > 1e-5 Ah` threshold rejected most of the very small coin-cell steps. Resampling each discharge to 80 capacity points recovered all 10,993 cycles.
* **~1000× dV/dQ mismatch:** Real cells have capacities of only 1–13 mAh, compared with 1.2–3.5 Ah for the synthetic cells. Real capacity was therefore rescaled to 0–2 Ah before calculating dV/dQ. This makes the features represent discharge depth rather than absolute cell capacity.

### SOC sweep

The model was trained on synthetic batteries with random `Initial_SOC` between 1.0 and 0.5. For every real cycle with SOH = 0.8 ± 0.02, eight truncated sub-traces were generated at:

`Initial_SOC = [1.0, 0.9, 0.8, 0.7, 0.6, 0.5, 0.4, 0.3]`

This allows the model to be tested below the SOC range it was trained on, meaning that the lower SOC points test **extrapolation rather than interpolation**.

This produced 87,944 real SOC-sweep variants (10,993 cycles × 8 SOC points), with all SOC buckets equally represented. Because of earlier coverage problems, the analysis initially focused on the 2.5–3.0 V target zone. All eight SOC buckets were pooled when applying the mutual-coverage filter: a voltage bin was retained only if both the real and synthetic data had at least 20% coverage.

### Initial EMPA results

The results were already strong across the entire SOC sweep:

| Initial_SOC | n | RF balanced | RF LFP recall | RF NMC recall | XGB balanced | XGB LFP recall | XGB NMC recall |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1.0 | 10,993 | 97.89% | 1.000 | 0.958 | 97.90% | 1.000 | 0.958 |
| 0.9 | 10,993 | 98.50% | 1.000 | 0.970 | 98.54% | 1.000 | 0.971 |
| 0.8 | 10,993 | 97.93% | 1.000 | 0.959 | 98.03% | 1.000 | 0.961 |
| 0.7 | 10,993 | 98.10% | 0.995 | 0.967 | 98.21% | 0.993 | 0.971 |
| 0.6 | 10,993 | 98.23% | 0.995 | 0.970 | 98.29% | 0.995 | 0.971 |
| 0.5 | 10,993 | 98.46% | 0.998 | 0.971 | 98.49% | 0.998 | 0.972 |
| 0.4* | 10,993 | 98.53% | 0.999 | 0.972 | 98.63% | 0.999 | 0.974 |
| 0.3* | 10,993 | 98.28% | 0.993 | 0.973 | 98.32% | 0.992 | 0.974 |

![Screenshot 2026-10-07 at 15 11 59](https://github.com/user-attachments/assets/6c85fdf6-abd3-4662-8ca5-9ade4bc479bb)

*Below the synthetic training range of approximately `Initial_SOC = 0.50–0.99`, so these points represent extrapolation.*

### Expanding the SOH range

The pipeline was then extended to use a wider SOH range of 1.0–0.8 instead of only SOH = 0.8. This allowed all available voltage bins to be considered.

The number of surviving bins increased from **5 to 7**. The wider SOH range allowed less-degraded, higher-SOH LFP cells to reach further into the 3.1–3.3 V region. At fixed SOH = 0.8, synthetic LFP did not reach this region, resulting in 0% coverage there.

This improved performance further, reaching **99.14% balanced accuracy for Random Forest and 99.15% for XGBoost**.

### Adding the CALCE dataset

The CALCE dataset was then added to test whether the model generalized further. However, several dataset-specific issues were found. One of the three NMC batteries never drops below 3.49 V, while CALCE uses a low-OCV protocol that pushes the LFP dV/dQ magnitude outside the range learned from the synthetic data.

Both models therefore classified only 2 of 4 cells correctly:

* Raw accuracy: **50.00%**
* Balanced accuracy: **50.00%**
* LFP recall: **0.000**
* NMC recall: **1.000**

This showed that the strong EMPA results did not automatically transfer to every dataset.

### Extending the SOC range and identifying the simulation problem

The models were then evaluated across all three datasets using a larger SOC grid:

`[1.0, 0.9, 0.8, 0.7, 0.6, 0.5, 0.4, 0.3, 0.2, 0.15, 0.1, 0.05]`

When extending the training data to these lower SOC values, a new problem appeared. The original approach generated each low-SOC battery by starting the simulation at that SOC with a rested, uniform concentration state. With this approach, EMPA performance collapsed to near chance across most SOC points.

Several possible causes were investigated.

**Attempt 2:** Increasing `VARIATIONS_PER_SIZE` from 83 to 158 did not fix EMPA. The wider SOC range spread the same 249 batteries more thinly across the voltage bins, reducing LFP coverage in the two most important bins from 100% to 60–75%.

**Attempt 3:** Scaling `T_INTERP_N_POINTS` with `Initial_SOC` fixed severe dV/dQ numerical noise caused by very small dQ steps at low SOC. This removed the wild oscillations and restored normal variance, but it did not improve EMPA performance.

**Ablation:** Filtering the cleaned training set back to `Initial_SOC >= 0.5` restored **99.14% RF and 98.99% XGB balanced accuracy** on EMPA. This showed that the main problem was not undersampling or numerical noise, but the inclusion of rested low-SOC synthetic batteries.

A rested battery at a given SOC is physically different from a real cell that has reached the same SOC through continuous discharge. The real datasets contain continuously cycled cells, whereas the synthetic low-SOC batteries had been initialized directly at their target SOC. They therefore represented a physical state that was not present in the real data.

**Attempt 4 (final):** The simulation was changed to first simulate one continuous discharge from near-full charge and then use `truncate_at_soc()` to cut the profile at each target SOC. This better matches the continuously cycled real datasets.

Inspection confirmed that the new approach produced smooth, monotonically decreasing voltage profiles with sensible dV/dQ values, even at the deepest truncation (`Initial_SOC = 0.05`).

The resulting SOC-sweep performance is shown below.

![image](https://github.com/user-attachments/assets/29c11b45-ff69-4d37-8db3-7bdf19f2ceba)

### Testing on SNL

The final model was then tested on another genuinely independent dataset: the **Sandia National Laboratories (SNL) 18650 cylindrical cell dataset**.

Random Forest was used for this analysis because the previous experiments showed that XGBoost never exceeded approximately 54% balanced accuracy on EMPA across the SOC grid.

The SNL dataset contains 43 independent physical cells, providing both a larger number of cells and a more balanced chemistry split than the other real datasets. Files that did not cover the full 0–100% SOC range were excluded because they could not be used for the complete SOC sweep.

The existing continuous-discharge synthetic training set could be applied directly without further resimulation.

However, SNL performance was only **42–48% balanced accuracy**, approximately at or below chance, across the SOC grid.

The reason became clear from the feature importance analysis. The model relies heavily on the two deepest discharge intervals, where synthetic NMC and LFP have a large difference in dV/dQ. In the real SNL cells, however, the LFP cells have a very steep voltage knee in this same region, sometimes even steeper than the real NMC cells. The model therefore interprets the real SNL LFP profiles as NMC.

This indicates that the problem is not simply a failure of the classifier, but a **sim-to-real mismatch in the electrochemical behaviour of the specific SNL cells**. The synthetic model learned a strong NMC/LFP signal from the calibrated PyBaMM data, but that signal does not transfer to the SNL cell design.

---

The next experiment investigated whether the gradual performance decline observed in experiments 26/27 was caused by pooling all 12 Initial_SOC levels into a single model. In the pooled approach, the mutual-coverage filter was applied across all SOC levels together. This meant that high-voltage bins could remain in the feature set because they had good coverage at high SOC, even when a battery truncated to a lower SOC had no real data in those bins. These missing features were then median-imputed, which increasingly biased the model toward predicting NMC as SOC decreased. To test this, a separate Random Forest was trained for each Initial_SOC point. The synthetic training data was truncated to the same SOC as the real test data, and the existing ≥20% mutual-coverage filter was applied separately at each SOC point. This allowed the feature set to adapt to the voltage range actually available at each SOC without using a hand-picked voltage range or generating new simulations.

The results were mixed, seen below.
![Screenshot 2026-10-08 at 15 36 02](https://github.com/user-attachments/assets/a1b9d0c2-5aa2-4151-8159-304c2b661643)

The experiment confirmed the expected pattern: as Initial_SOC decreases, fewer voltage bins survive for all datasets (CALCE: 13→6, EMPA: 7→4, exp07: 9→4, SNL: 15→11).

However, a bin surviving does not mean it is reliable. Some newly included bins have weak coverage or fall outside the synthetic calibration range and can hurt performance. The pooled model avoided some of these unreliable bins by requiring them to work across all SOC levels, but this also removed useful high-voltage features at high SOC. This was not pursued further, but a stricter 30–40% coverage threshold could be a natural next step to exclude the unreliable bins without manually selecting voltage ranges.

Some fixes were tested to improve SNL results by recalibrating the LFP OCP tail parameter, using the same approach as Experiment 21. However, the parameter could not reproduce the steeper SNL LFP profiles: changing the rate constant had no effect beyond about −3.4, and changing the tail coefficient had no effect on the simulated discharge at all. The SNL cells required a target value of about −6.67, so this OCP parameterization could not close the gap and the approach was not pursued further.

Experiment 32 then tested several approaches to improve the low SOC results. The first focused on the voltage cutoff. Since EMPA is the largest datset, 0% SOC was redefined project wide as a single fixed absolute voltage of ~2.5 V, based on EMPA’s empirically observed real stopping point. This same cutoff was then applied consistently to the real data from exp07, EMPA, and SNL, as well as to the synthetic data generator. Per SOC models were also introduced again and improved EMPA at higher SOC but still failed below 0.4 SOC.

The remaining problem was traced to a **shape mismatch between real and synthetic LFP dV/dQ curves**. Real EMPA LFP reached much steeper values at higher voltages than the synthetic data. Since the previously tested OCP and diffusivity adjustments could not fix this, the negative electrode capacity balance was tested instead.

Reducing the negative electrode scaling factor to **0.7** shifted the synthetic LFP curve to closely match the real EMPA data. When tested in the classifier, this completely removed the EMPA accuracy drop at SOC 0.4–0.3, improving it from around 50% to **99%**. However, the change also reduced exp07 performance at higher SOC and only partly improved SNL.

Overall, the fix confirmed that **negative electrode capacity balance was an important source of the EMPA mismatch**, but one shared synthetic LFP calibration cannot perfectly match all three real datasets.

Why these test lead to this conclusion can also be visualised. In the plot below, the different absolute capacities are obvious (SNL LFP ~1Ah, EMPA ~2Ah, exp07 up to ~5.7Ah) and so are different plateau shapes (exp07's LFP plateau sits highest and longest; SNL's and EMPA's sit lower and end sooner).
![Real discharge curves, individual traces](https://raw.githubusercontent.com/Linafina100/MLResearchInternship/main/experiments/32_fixed_voltage_cutoff_soc_sweep/plots/real_discharge_curves_comparison.png)

This can be further visualised by to the left, visualising the average raw Voltage-vs-Charge to one curve and color per (dataset, chemistry). Right panel is the average dV/dQ vs. voltage, computed the same way the classifier's own features are built (point-to-point per trace, median per 0.1V bin -- NOT a derivative of the smooth left-panel curve). The right panel is the more direct evidence: in the classifier's actual feature space, exp07's LFP curve (solid purple) crashes steeply around 3.5-3.7V where EMPA's and SNL's stay flat; SNL's curves (green) swing sharply in the 2.6-2.8V range where the other two don't.

![Average discharge curves and dV/dQ](https://raw.githubusercontent.com/Linafina100/MLResearchInternship/main/experiments/32_fixed_voltage_cutoff_soc_sweep/plots/average_discharge_curves.png)

Every feature above is an ABSOLUTE dV/dQ value, which scales with a cell's physical size (Ah). Two candidate scale-invariant transforms, where therefore tested, needing no prior knowledge about the chemistries: row-wise Z-SCORE and RATIO-TO-MEDIAN (Each row must have at least 3 valid bins. This prevents NaN and inf values caused by rows with almost no variation). RATIO-TO-MEDIAN was chosen over Z-score: both align cross-dataset scale well, but Z-score partially washes out LFP-vs-NMC separation within a dataset, while ratio-to-median preserves it better. SNL does NOT benefit the same way: at low SOC (0.2) its ratio-to- median curves go flat (~1.0) for both chemistries -- a genuine SHAPE mismatch (not a scale mismatch) a row-wise transform cannot fix.

### Full run (exp07 + EMPA) and a coverage bug

`evaluate_per_soc_point_models_ratio_to_median.py` uses the same per-SOC structure as the original evaluation, but adds **ratio-to-median normalization**: each row is divided by its own median across the observed bins. The same synthetic dataset was used, with this normalization added on top of the negative-electrode-balance fix.

The first run showed a large improvement for exp07, from **50–63% to 97–99% balanced accuracy** at Initial_SOC 1.0–0.5. However, EMPA became unstable at SOC 0.7–0.5.

**The cause was a coverage bug.** The shared `feature_engineering.py` filter checks coverage across both chemistries combined, rather than separately for LFP and NMC. This meant a bin could pass the 20% threshold because of NMC data even when LFP had **0% coverage**. For example, synthetic LFP had no data in the 3.3–3.2 V bin, while synthetic NMC had 100%. The missing LFP values were therefore filled with an imputed value, creating an uninformative feature for the LFP class.

**The fix:** a new filter checks coverage separately for all four battery chemistry groups and removes a bin if any group has less than 20% coverage. This was added only to this experiment on top of the existing filter.

### Final results

| Initial_SOC | exp07 | EMPA |
| :--- | :--- | :--- |
| 1.0 | 97.91% | 92.84% |
| 0.9 | 98.35% | 99.95% |
| 0.8 | 98.26% | 99.87% |
| 0.7 | 98.35% | 99.92% |
| 0.6 | 98.52% | 99.64% |
| 0.5 | 98.80% | 99.09% |
| 0.4 | 70.82% | 99.06% |
| 0.3 | 58.01% | 50.00% |
| 0.2 | 50.00% | 38.09% |
| 0.15 | 48.40% | 48.59% |
| 0.1 | 21.48% | 50.60% |
| 0.05 | n/a | n/a |

![image](https://github.com/user-attachments/assets/d49fe622-c081-4f54-8d2c-409019b511bb)

The EMPA dip at **0.7–0.5 is resolved**, with accuracy now around 99% from SOC 0.9 down to 0.4. SOC 1.0 dropped slightly because the stricter filter also removed a genuinely thin bin with only 19.8% real NMC coverage.

### Main conclusions

* **exp07 and EMPA reach ~97–100% accuracy from full charge to SOC 0.5**, a major improvement over the previous absolute-dV/dQ results.
* **Performance still falls to around chance below SOC 0.3.** There is too little voltage information left in the truncated profiles, so normalization cannot solve this.
* **exp07 at SOC 0.1 got worse** after the coverage fix (53.05% → 21.48%). This was already an unreliable SOC level, but the reason for the additional drop is not yet understood.
* **SNL was excluded.** Its low-SOC problem appears to be a **shape mismatch rather than a scale mismatch**, so ratio-to-median does not solve it.