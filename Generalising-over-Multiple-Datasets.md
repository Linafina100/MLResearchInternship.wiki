So far, all sim-to-real experiments (07, 16–21) have trained on synthetic PyBaMM data and tested on the same small real dataset: 1 LFP and 3 NMC cells. The two calibration constants behind the best result in experiment 21 were also tuned directly to this dataset. This raises the question: do these settings generalize, or are they overfit to this specific dataset?

This experiment tests that by using the same trained pipeline and synthetic data without resimulation, but evaluating it on a completely independent dataset: the EMPA RO-Crate dataset. It contains 199 real coin cells (167 NMC, 32 LFP) from a different lab and cell format than the original dataset. The EMPA dataset differs from the synthetic assumptions in two ways: all cells were tested at 25°C, which is within the synthetic 15–35°C range, and C-rate varies by cell (about 0.07–1.3C), with no cells reaching SOH = 0.8 at the synthetic 0.1–0.2C range. Therefore, the real test set is matched on SOH = 0.8 only and uses the actual C-rate range.

The pipeline needed preprocessing of the raw files, done with build_real_empa_dataset.py. This step uses the metadata for each chemistry, reads the parquet file, splits each cycle into its discharge phase and derives capacity by cumulative trapezoidal integration of |current| over time. Furthermore BOL (beginning-of-life) capacity per cell was calculated as the max discharge capacity over its first 10 cycles and SOH(cycle) = capacity(cycle)/BOL.

Three silent data-quality issues were found and fixed:

False discharge segments: Long, low-voltage rest periods were mistaken for discharges.
Real data dropped: The fixed dQ > 1e-5 Ah threshold rejected most tiny coin-cell steps. Resampling each discharge to 80 capacity points recovered all 10,993 cycles.
~1000× dV/dQ mismatch: Real cells were 1–13 mAh versus 1.2–3.5 Ah synthetic cells. Real capacity was therefore rescaled to 0–2 Ah before calculating dV/dQ, matching discharge depth rather than absolute cell capacity.

When doing a sweep across different initial SOC. The model trains on random initial SOC from 1.0 to 0.5 and then for every real cycle at SOH=0.8+/-0.02, it derives 8 truncated sub-traces one per Initial_SOC in [1.0, 0.9, 0.8, 0.7, 0.6, 0.5, 0.4, 0.3] this tests extrapolation, not just interpolation. Result: 87,944 real SOC-sweep variants (10,993 cycles x 8 buckets), all buckets equally sized. Because of earlier problems the sweep was investigated in 2.5 V - 3.0 V target zone. All 8 Initial_SOC buckets are pooled together for mutual-coverage filter (>=20% real+synthetic coverage per bin, else the bin is dropped).

## Result

| Initial_SOC | n | RF balanced | RF LFP recall | RF NMC recall | XGB balanced | XGB LFP recall | XGB NMC recall |
|---|---|---|---|---|---|---|---|
| 1.0 | 10,993 | 97.89% | 1.000 | 0.958 | 97.90% | 1.000 | 0.958 |
| 0.9 | 10,993 | 98.50% | 1.000 | 0.970 | 98.54% | 1.000 | 0.971 |
| 0.8 | 10,993 | 97.93% | 1.000 | 0.959 | 98.03% | 1.000 | 0.961 |
| 0.7 | 10,993 | 98.10% | 0.995 | 0.967 | 98.21% | 0.993 | 0.971 |
| 0.6 | 10,993 | 98.23% | 0.995 | 0.970 | 98.29% | 0.995 | 0.971 |
| 0.5 | 10,993 | 98.46% | 0.998 | 0.971 | 98.49% | 0.998 | 0.972 |
| 0.4* | 10,993 | 98.53% | 0.999 | 0.972 | 98.63% | 0.999 | 0.974 |
| 0.3* | 10,993 | 98.28% | 0.993 | 0.973 | 98.32% | 0.992 | 0.974 |

\* extrapolation: below the synthetic training data's own Initial_SOC
range (~0.50-0.99).

<img width="905" height="323" alt="Screenshot 2026-10-07 at 15 11 59" src="https://github.com/user-attachments/assets/6c85fdf6-abd3-4662-8ca5-9ade4bc479bb" />

The pipeline was the extended to match real cicumstances more with a SOH range 1.0 - 0.8 and a usage of all voltage bins. This improved results further. This lead to 7 bins survive now vs. 5 before -- widening the SOH range let LFP's less-degraded (higher-SOH) cells reach further up its plateau into 3.1-3.3V, a region that at fixed SOH=0.8 LFP's synthetic voltage never touched (0% coverage, per experiment 01's structural LFP-vs-NMC ceiling discussion). This lead to improved results, 99.14% balanced accurracy for Random Forest and 99.15% for XGBoost. 

Another dataset, CALCE, was then added to the pipeline. However, there was multiple issues connected to this dataset. First of all, one of the three NMC batteries never drops below 3.49 V. Additionally, CALCE runs a low OCV-protocol which pushes the LFP dV/dQ magnitude outside the range. The results for both models were 2/4 correct, raw accuracy 50.00%, balanced accuracy 50.00%, LFP recall 0.000, NMC recall 1.000. 

It was then further investigated how well the models generlized over all three datasets, exp07, EMPA and CALCE for the SOC range Initial_SOC grid: [1.0, 0.9, 0.8, 0.7, 0.6, 0.5, 0.4, 0.3, 0.2, 0.15, 0.1, 0.05]. When lowering the SOC range a new way of generating data for training was needed. This works by solving ONE full discharge from near-full charge, then slice it with truncate_at_soc() at each target SOC point
