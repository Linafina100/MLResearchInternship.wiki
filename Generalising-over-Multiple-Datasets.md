There are architectural challenges in generalizing the machine learning model for battery chemistry classification (LFP vs. NMC) across different datasets and physical battery sizes. The focus is on transitioning to robust, scale-invariant predictions suitable for the dynamic environment of a recycling line (unknown SOC/SOH).

## Dataset Summary

* **exp07:** Real-world data from high-capacity battery cells (large physical format).
* **EMPA:** Real-world data from low-capacity cells.
* **SNL:** Real-world test data from small battery cells (~1–3 Ah).

---

## 1. Scale Dependency and Physical Size (Resolved)

**Symptom:**
In the original framework, the dV/dQ features (voltage slope) were calculated based on absolute Ampere-hours (Ah). Because these values are directly proportional to the physical size of the battery, the Random Forest model learned to classify the cells' *dimensions* rather than their *chemistry*. This caused the small cells (EMPA and SNL) to be misinterpreted and compressed toward zero on the y-axis compared to the large-scale exp07 cells.

**Solution: Ratio-to-Median Scaling**
Since batteries arrive at the recycling line with unknown residual capacity, we cannot normalize the total capacity (Q) from 0 to 1 (we do not know where 1 is). Instead, a row-wise shape normalization is applied:

1. Calculate the dV/dQ for the specific observed window.
2. Divide each individual window's (bin's) value by the row's own median for the observed window.
3. The result makes the features **scale-invariant** — the model now exclusively analyzes how the curve changes relative to its own baseline. This creates a clear convergence in the shallow and mid-voltage ranges and successfully isolates the LFP dip between exp07 and EMPA.

---

## 2. Sparse Data and Extreme Volatility (Resolved)

**Symptom:**
Initial tests using row-wise normalization caused extreme, artificial spikes (EMPA NMC showed swings from +25 down to -150) and pipeline crashes due to "invalid value" (NaN/Inf) division errors.

**Root Cause:**
Batteries that terminate discharge extremely early leave the deepest voltage windows virtually empty. Mathematical operations on these windows led to division by near-zero (causing massive artificial spikes) or division by zero with zero variance (causing crashes).

**Implemented Solution:**

* **Chemistry Coverage Filter:** A static requirement of `≥20%` data coverage per voltage window, which trims away the sparse outliers and stabilizes the denominator.
* **Minimum Bins Guard:** A hard threshold (`min_bins >= 3`) that forces the code to ignore rows lacking sufficient data to form a meaningful geometric shape.

---

## 3. Structural Shape Mismatch – "The LFP Knee" (Open Problem)

**Symptom:**
At deep discharges (e.g., SOC=0.2), the alignment falls apart for the SNL dataset. Unlike exp07 and EMPA (which continue to rise steeply in the normalized dV/dQ scale at voltages below 2.8V), the SNL curves flatten out completely around ~1.0. The separation between LFP and NMC disappears entirely for SNL at these depths.

**Root Cause: Physics Calibration vs. Reality**
This is a **structural error**, not a scaling error. The ratio-to-median transform works exactly as intended — the issue is that the shape it tries to highlight differs from the model's synthetic training foundation.

* The synthetic training data from the PyBaMM simulator is calibrated with an OCV (Open Circuit Voltage) curve that yields a relatively soft, progressive voltage drop for LFP.
* The real-world small cells in the SNL dataset exhibit a much **sharper voltage drop** (a "knee") at the end of the discharge.
* Because SNL's bin-to-bin change is so sudden and extreme at the deep end, the variance relative to the window's own median becomes negligible. The model fails to find the soft slope behavior it expects.

**Forward-Looking Actions**
A mathematical transformation of the observed window can never correct a geometric difference between the simulator and reality. To include SNL and similar batteries in the production model, upstream adjustments are required:

1. **Parametric Recalibration:** Replace the parameter set in PyBaMM with physics data that forces a sharper LFP knee at low voltages.
2. **Geometric Data Augmentation:** Apply artificial distortions to the existing PyBaMM data post-simulation to train the Random Forest model to recognize *both* soft and sharp voltage drops as valid LFP signatures.