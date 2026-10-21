The pipeline was evaluated with 6 independent, experimental datasets: CALCE, Single-Cell LFP Degradation Dataset and Multi-Temperature NMC Degradation Dataset (combined to dataset named exp07 in this project), EMPA, SNL. More information about these datasets can be found below.

# Center for advanced life cycle engineering (CALCE), University of Maryland
## References
[CALCE Battery Research Group Data](https://calce.umd.edu/battery-data)

---

## 1. Selected Datasets & Chemistries
* **Testing Temperature:** 25 °C

| Cell Model | Form Factor | Chemistry | Selected Files / Samples | Temperature |
| :--- | :--- | :--- | :--- | :--- |
| **Samsung INR 18650-20R battery** | Cylindrical 18650 | LiNiMnCo / Graphite (NMC) | Low-current OCV (Sample 1 and Sample 2) | 25 °C |
| **A123 battery** | Cylindrical 18650 / 26650 | LiFePO<sub>4</sub> (LFP) | Low-current OCV | 25°C |


## 2. Test description
### Samsung INR 18650-20R battery (NMC)
The idea of this test was to estimate state of charge (SOC) based on open circuit voltage (OCV) data. Both low-current OCV and incremental-current OCV test were executed and compared in terms of accuracy, convergence time and robustness. However, this project only used the data from low-current OCV testing since the previously build synthetic based pipeline focused on continuous discharge data. 

The low-current OCV test applied a low current to charge and discharge the battery at 25°C. This was done in five steps: 
* The battery was charged to its upper cut-off voltage value of 4.2 V at constant current of 1C-rate
* Secondly, it was charged at constant voltage until its current was reduced to 0.01C
* Then, it was discharged at constant rate of C/20 until voltage dropped to 2.5 V
* Finally, it was fully charged at constant rate of C/20 to 4.2 V again

The data was recorded in two excel files. 

### A123 battery (LFP)
To further test SOC estimation, the dependency of ambient temperature was investigated. As a part of the workflow low-current OCV-SOC tests were conducted, and this data was used for the project. However, no test description is available for non-CALCE consortium members. The data was recorded in two excel files. 

## 3. Output data
All four files contained measurements of voltage, current and time; however, they were stored with different column names and in different units. Some of the files contained derived metrics such as capacity. 

## 4. Dataset Application & Preprocessing

### Data integration
To obtain a dataset consisting of both NMC and LFP batteries, the four files were merged into one dataset. In practice, this meant standardising units and column names. 

### Real-to-sim
The CALCE data was merged into one dataset and used for validation of the classifier trained on simulated data (experiments/09_calce_data_integration).  

### Future application 
Future experimental extensions using this specific CALCE dataset may be limited due to the small sample size.


---
# Single-Cell LFP Degradation Dataset and Multi-Temperature NMC Degradation Dataset

Due to the lack of large datasets containing both LFP and NMC batteries, two independent datasets were combined to evaluate the model on real battery data. 

## 1. Single-Cell LFP Degradation Dataset (Pérez Vega-Leal et al., 2024)
* **Reference:** Pérez Vega-Leal, A., Perales Esteve, M. Á., & Martínez Heredia, J. M. (2024). *Experimental dataset of charge and discharge tests of a LiFePO4 rechargeable battery*. [Data in Brief, 54, 110411](https://doi.org/10.1016/j.dib.2024.110411)
* **Cell Architecture:** Single real cylindrical commercial cell (LiFePO<sub>4</sub> 32700 format, nominal capacity $6000\text{ mAh}$).
* **Cycling Scope:** 579 complete discharge cycles.
* **Test Protocol:**
  * Initial rest period.
  * Constant-current discharge at $6\text{ A}$ (1C rate) down to a $2.5\text{ V}$ cutoff.
  * Secondary relaxation/rest period.
  * Temporal resolution: approximately $1\text{ Hz}$ continuous sampling.
* **Role in Pipeline:** Serves as a high-capacity, high-resolution single-cell reference for LFP degradation trajectory tracking and rest-relaxation dynamic analysis.

---

## 2. Multi-Temperature NMC Degradation Dataset (Zhu et al., 2022)
* **Reference:** Zhu, J. et al. (2022). *Fast-charging and degradation of lithium-ion batteries across temperatures*. [Nature Communications, 13, 2800](https://doi.org/10.1038/s41467-022-29837-w)
* **Cell Architecture:** Real commercial pouch/cylindrical NMC cells.
* **Evaluated Samples:** Three distinct cells tested across different thermal environments:
  * `CY25-05_1 #1` (tested at 25 °C)
  * `CY35-05_1-#1` (tested at 35 °C)
  * `CY45-05_1-#1` (tested at 45 °C)
* **Cycling Scope:** 1,782 total discharge cycles across the three specimens.
* **Role in Pipeline:** Provides thermal-stress aging profiles to evaluate chemistry classification robustness and model generalization across varying operational temperatures (25 °C, 35 °C, and 45 °C).

---

## Dataset Summary Comparison

| Dataset Source | Chemistry | Cell Format | Nominal Capacity | Cycles Included | Key Operational Conditions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Pérez Vega-Leal et al. (2024)** | LiFePO<sub>4</sub> (LFP) | Cylindrical 32700 | 6000 mAh | 579 cycles | 6 A discharge to 2.5 V, ~1 Hz sampling, rest periods |
| **Zhu et al. (2022)** | NMC | Commercial cell | Varied | 1,782 cycles (3 cells) | Multi-temperature aging (25 °C, 35 °C, 45 °C) |
---

# EMPA: Aurora Robotic Platform

## References & Data Availability

* **Research Article:**  
  [Toward an Autonomous Robotic Battery Materials Research Platform Powered by Automated Workflow and Ontologized Findable, Accessible, Interoperable, and Reusable Data Management](https://doi.org/10.1002/batt.202500155) (*Batteries & Supercaps*, 2025)

* **Open Research Dataset (Zenodo):**  
  [Aurora Cycling Time-Series and BattINFO Metadata Dataset](https://doi.org/10.5281/zenodo.15481956)

## 1. Battery Chemistries & Cell Configurations

* **Cell Format:** Standard CR2032 / R2032 coin cells.
* **Cell Component Dimensions:**
  * Positive electrode (cathode): 14 mm diameter disc.
  * Negative electrode (anode): 15 mm diameter disc (oversized relative to the cathode to prevent edge effects and lithium plating).
  * Separator: 16 mm diameter disc (Whatman GF/D glass fiber or Celgard 2500 polypropylene).
  * Spacer & Spring: 1.0 mm stainless steel spacer and conical spring.
* **Evaluated Chemistries:**
  * **NMC622 || Graphite:** LiNi<sub>0.60</sub>Mn<sub>0.20</sub>Co<sub>0.20</sub>O<sub>2</sub> cathode (1.0 mAh cm⁻² nominal) with graphite anode (1.2 mAh cm⁻² nominal)[cite: 1].
  * **NMC811 || Graphite:** LiNi<sub>0.83</sub>Mn<sub>0.10</sub>Co<sub>0.07</sub>O<sub>2</sub> cathode (1.0 mAh cm⁻² nominal) with graphite anode (1.2 mAh cm⁻² nominal)[cite: 1].
  * **LFP || Graphite:** LiFePO<sub>4</sub> cathode (1.0 mAh cm⁻² nominal) with graphite anode (1.2 mAh cm⁻² nominal)[cite: 1].* **Standard Electrolyte Formulation:**
  * $1.0\text{ M LiPF}_6$ dissolved in ethylene carbonate (EC) and ethyl methyl carbonate (EMC) in a 3:7 volume ratio.
  * 2.0 mol% fluoroethylene carbonate (FEC) film-forming additive.
  * Dispensed volume: $100\ \mu\text{L}$ per coin cell.

---

## 2. Electrochemical Cycling Protocol

Testing is organized into a slow initial stabilization phase followed by continuous high-rate cycling[cite: 1]. Applied currents are normalized to the nominal geometric area of the positive electrode ($1.54\text{ cm}^2$).



```text
                 Phase 1: Formation (Cycles 1–3)                     Phase 2: Long-Term Aging (Cycles 4–1000)
       4.2 V -------------------------.                     4.2 V ----------.     .----------.
                                     \                                     \   /          \   /
                                      \                                     \ /            \ /
       2.5 V                           '-------...          2.5 V            '              '
             |<- CC: +0.1 mA/cm² ->|                               |<- CC: +1.0 mA/cm² ->|
                                   |<- CC: -0.1 mA/cm² ->|                               |<- CC: -1.0 mA/cm² ->|
             |<---------------- ~71 Hours -------------->|         |<-------- ~1.5 to 2.0 h / cycle --------->|
```


### Phase 1: Formation Cycling (Cycles 1 to 3)
* **Target Objective:** Facilitate homogeneous electrolyte wetting throughout the porous electrode matrices and build an initial passivating solid electrolyte interphase (SEI) on the graphite negative electrode.
* **Nominal Rate:** C/10 ($0.10\text{ mA cm}^{-2}$).
* **Charge Step (CC-CV):**
  * Constant Current (CC): Charge at $+0.10\text{ mA cm}^{-2}$ from open circuit up to the upper cut-off voltage ($4.2\text{ V}$ for NMC; $3.65\text{ V}$ for LFP).
  * Constant Voltage (CV): Hold cell potential at $4.2\text{ V}$ until the current decays below the cutoff threshold of $0.05\text{ mA cm}^{-2}$ (nominally C/20).
* **Discharge Step (CC):**
  * Constant Current (CC): Discharge at $-0.10\text{ mA cm}^{-2}$ down to the lower cut-off voltage of $2.5\text{ V}$.
* **Timeline Duration:** Each formation cycle requires approximately 23 to 24 hours, taking **~71 cumulative hours** across the 3 cycles.

### Phase 2: Long-Term Accelerated Cycling (Cycles 4 to 1000)
* **Target Objective:** Track long-term cell capacity fade, internal resistance growth, active lithium inventory loss, and cycling lifetime.
* **Nominal Rate:** 1C ($1.0\text{ mA cm}^{-2}$).
* **Charge Step (CC-CV):**
  * CC charge at $+1.0\text{ mA cm}^{-2}$ to $4.2\text{ V}$.
  * CV hold at $4.2\text{ V}$ until the current decays to $0.05\text{ mA cm}^{-2}$.
* **Discharge Step (CC):**
  * CC discharge at $-1.0\text{ mA cm}^{-2}$ down to $2.5\text{ V}$.
* **Timeline Duration:** Each cycle takes approximately **1.5 to 2.0 hours**, executing for 1,000 continuous cycles.

---

## 3. Output Data Streams & Ontological Standards

Experiments output synchronized time-series cycling data mapped directly to physical assembly metadata, adhering to FAIR (Findable, Accessible, Interoperable, and Reusable) data standards:

### Time-Series Cycling Data
* **Measured Signals:** Absolute experiment time ($t$), cell voltage ($V$), current ($I$), normalized current density ($j$), cumulative charge/discharge capacity ($Q$), cycle index, and operational sub-step tags (CC charge, CV taper, CC discharge).
* **EIS Telemetry:** Intermittent electrochemical impedance spectroscopy spectra (Nyquist and Bode parameters) captured via BioLogic channels.
* **Derived Analytical Metrics:**
  * Specific discharge capacity ($\text{mAh g}^{-1}$, normalized by the active mass loading measured inline by the balance).
  * Coulombic efficiency per cycle.
  * Incremental capacity analysis ($\text{d}Q/\text{d}V$ differential capacity profiles).
  * Capacity retention normalized to cycle 1.
* **File Standards:** Linux Foundation Energy Battery Data Alliance **Battery Data Format (BDF)**, exported concurrently as:
  * Plain-text comma-separated files (`.csv`).
  * Columnar binary Apache Parquet files (`.parquet`).

### Experimental & Provenance Metadata
* **Assembly Metadata:** Electrode punch diameters, substrate thicknesses, dry disc masses, calculated active mass loadings, and negative-to-positive capacity balance (**n:p ratio**).
* **Formulation Metadata:** Solvent mixing fractions, chemical purity, salt concentrations, additive fractions, and dispensing volumes.
* **Mechanical & Environmental Conditions:** Crimping force ($6.2\text{ kN}$), placement misalignment offset (measured in mm via camera feeds), channel identifiers, and climate chamber temperature ($25^\circ\text{C}$).
* **Ontological Schema:** Stored in machine-actionable, linked-data **JSON** structured according to the **BattINFO** ontology schema (generated and validated using the *BattINFO Converter* tool).

---

## 4. Dataset application

### Real-to-sim
Initilly this data is used as test data in a model trained on simulated data ('experiment\22_empa_rocrate_sim_to_real' and 'experiment\23_empa_soc_sweep'). 

### Future application 
The data will potenitally be used as training data. 

# Sandia National Laboratories (SNL)

## References 

[Degradation of Commercial Lithium-Ion Cells as a Function of Chemistry and Cycling Conditions](https://iopscience.iop.org/article/10.1149/1945-7111/abae37)

All raw cycling records and processed diagnostic files are available on [batteryarchive.org](https://batteryarchive.org) under a standardized directory schema:
* **Summary Files (`*_cycle_data.csv`)**: Row-by-row cycle-level summaries providing cycle index, charge capacity, discharge capacity, charge energy, discharge energy, maximum/minimum temperature, and round-trip efficiency.
* **Continuous Time-Series Files (`*_timeseries.csv`)**: High-rate sequential logs containing raw timestamped arrays for test time ($t$), cycle index, step index, voltage ($V$), current ($I$), and thermocouple temperature ($T$).


---
## 1. Selected Datasets & Chemistries 
A total of 30 LFP cells and 32 NMC cells was used, NCA cells was excluded. 


| Cell Model | Form Factor | Chemistry | Selected Files / Samples | Temperature | V-span|
| :--- | :--- | :--- | :--- | :--- | :--- |
| **LG Chem** |  18650HG2 | LiNiMnCo (NMC811) | `*_timeseries.csv` | 15, 25, 35 °C | 2.0V - 4.2V |
| **A123 battery** | APR18650M1A| LiFePO<sub>4</sub> (LFP) | `*_timeseries.csv` | 15, 25, 35°C | 2.0V - 3.6 V |

---
## 2. Experimental details
The cells were cycled under constant current square wave duty cycles across 12 varying conditions:
| SOC, Temp, C-rate  |  |  |  |
| :---  | :--- | :---  | :--- |
| 40-60%, 25°C, 0.5C | 0-100%, 15°C, 1C | 0-100%, 15°C, 2C | 40-60%, 25°C, 3C |
| 20-80%, 25°C, 0.5C | 0-100%, 25°C, 1C | 0-100%, 25°C, 2C | 20-80%, 25°C, 3C |
| 0-100%, 25°C, 0.5C | 0-100%, 35°C, 1C | 0-100%, 35°C, 2C | 0-100%, 25°C, 3C |

### Cycling protocol 
The cycling pipeline follows a closed-loop, adaptive structure designed to monitor degradation systematically over long test horizons:

1. **Pre-Test Initialization**: Cells are thermally equilibrated in environmental chambers for 24 hours at the target temperature (15°C, 25°C, or 35°C), discharged, and characterized with a baseline Electrochemical Impedance Spectroscopy (EIS) sweep at 0% SOC.
2. **Standard Capacity Check (Diagnostic Benchmark)**: Every round begins and ends with three full 0%–100% SOC reference cycles at 0.5C (CCCV charge with a 0.05 A cutoff taper) to measure current capacity and round-trip efficiency under consistent conditions. 
3. **Stress Aging Block**: The cell undergoes repeated cycling (125 to 1,000 cycles) under its designated combination of ambient temperature, DOD window (40%–60%, 20%–80%, or 0%–100%), and discharge rate (0.5C to 3C), always charging at 0.5C.
4. **Adaptive Health Feedback**: EIS sweeps are repeated at approximately every 3% cumulative capacity loss[cite: 1]. If a cell loses more than 5% capacity within a single round, the cycle count of the next block is halved to capture rapid degradation kinetics with higher resolution.
5. **Termination Benchmark**: The loop repeats until the cell degrades to 80% of its initial nominal capacity, marking the end of the test.

---
## 3. Data and Repository Structure

The dataset from this study captures battery degradation across two temporal dimensions: macro degradation tracking over months of operation and high-frequency micro time-series logging during cycling.

### Macro Time-Series (Long-Term Aging Metrics)
Long-term degradation curves track cell health as a function of **Equivalent Full Cycles (EFC)** and cumulative operating time:
* **Equivalent Full Cycles (EFC)**: Evaluated as:
  $$\text{EFC} = \frac{\text{Cumulative Capacity Throughput (Ah)}}{\text{Nominal Cell Capacity (Ah)}}$$
  This normalizes usage across different DOD windows (e.g., five 40%–60% SOC cycles equal 1.0 EFC)
* **Discharge Capacity Retention (% of initial)**: Measured during the standard 0.5C diagnostic checks at the end of each round.
* **Cumulative Discharge Energy (kWh)**: Sum of energy delivered over all discharges up to the 80% capacity threshold, accounting for voltage plateaus and capacity differences.
* **Round-Trip Efficiency (RTE, %)**: Calculated per cycle as $\frac{E_{\text{discharge}}}{E_{\text{charge}}} \times 100$, tracking the growth of internal cell impedance over time.

### Micro Time-Series (High-Frequency Cycle Profiles)
At the individual cycle level, the continuous operational data logged by the Arbin testing system includes:
* **Cell Voltage ($V(t)$)**: Measured continuously between cutoff limits (2.0–3.6 V for LFP; 2.0–4.2 V for NMC). The shape and overpotential of the voltage plateau reflect polarization and state-of-health changes.
* **Current ($I(t)$)**: Tracks constant-current (CC) discharge/charge steps and the exponential current taper down to 0.05 A during the constant-voltage (CV) charging phase.
* **Surface Skin Temperature ($T_{\text{skin}}(t)$)**: Monitored via Kapton-taped thermocouples on the cell exterior to capture entropic heat generation and resistive Joule heating during higher C-rate discharge (1C–3C).
* **Periodic EIS Sweeps**: Intermittent impedance spectra ($Z', Z''$) collected at approximately 3% capacity loss intervals to resolve charge-transfer resistance ($R_{\text{ct}}$) and solid-state diffusion kinetics[.

# Experimental Data of Three Lithium-Ion Batteries Under Galvanostatic Discharge Tests at Different C-Rates and Operating Temperatures

## References

* **[Dataset Link](https://github.com/Linafina100/MLResearchInternship/wiki/Data/_edit)**
* **[Research Paper](https://www.sciencedirect.com/science/article/pii/S2352340921001785)**

This study was conducted by E. Catenaro, D.M. Rizzo, and S. Onori at Stanford University.

---

## Introduction

This dataset has not yet been utilized in the pipeline. This documentation serves as a reference for possible future use.

---

## 1. Batteries

All batteries feature a graphite-based anode composition, while the cathode composition varies across models:

* **NCA:** Panasonic NCR-18650B (3350 mAh) *(not used in this study)*
* **NMC:** LG Chem INR21700-M50 (4850 mAh)
* **LFP:** A123 Systems ANR26650m1-B (2500 mAh)

> **Note:** There are six samples tested for each chemistry.

---

## 2. Test Description

The primary goal of this study is to characterize and compare the cells in terms of discharge capacity, discharge efficiency, thermal robustness, specific energy, and specific power.

* **Charging:** Each battery is first fully charged through a CC-CV protocol.
* **Discharge Profile:** A galvanostatic (constant current) discharge profile is applied from 100% state of charge until the voltage cut-off limit is reached (2.5 V for NMC and 2 V for LFP).
* **Temperature Conditions:** Discharges are performed under controlled temperatures of 5°C, 25°C, and 35°C.
* **Discharge Rates (NMC):** C/20, 1C, 2C, 3C, and 5C.
* **Discharge Rates (LFP):** C/20, 1C, 2C, 3C, 5C, 10C, 15C, and 20C.
* **Measurements:** Voltage, current, and cell surface temperature are recorded for each cell and experiment.

---

## 3. Data Integration to Existing Pipeline

Currently, our simulation script (`simulate_batteries.py`) targets capacities of **1,200 mAh, 2,000 mAh, and 3,500 mAh** with C-rates ranging from **0.1C to 0.2C**. 

Because these parameters diverge from the physical dataset, we may need to update our simulations to ensure proper model generalization. 

* **Recommended First Step:** Restrict initial validation to **25°C data** for both NMC and LFP, utilizing exclusively the **C/20 C-rate**.

---

## Future Application

This dataset can be used to expand experimental testing and model validation in future pipeline iterations.