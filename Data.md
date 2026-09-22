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

## 2. Robotic Experimental Platform (Aurora)

The Aurora platform integrates three continuous, automated experimental workflows inside an inert argon glovebox (MBraun) using a modified 4-axis Chemspeed SwingXL robotic deck:

1. **Automated Electrolyte Formulation:**
   * Gravimetric and volumetric mixing of stock concentrate solutions into custom solvent-to-salt and additive ratios.
   * Validated against offline 400 MHz Nuclear Magnetic Resonance (NMR) and oscillating U-tube densitometry.
2. **Automated Coin Cell Assembly:**
   * High-precision disc picking using interchangeable pneumatic tools.
   * Inline gravimetric mass recording of every individual positive and negative electrode on an analytical balance prior to assembly.
   * Algorithmic capacity balancing (automated n:p ratio matching).
   * Automated component stacking, electrolyte dispensing ($100\ \mu\text{L}$), and final hydraulic crimping at $6.2\text{ kN}$ across parallel dies.
   * In-situ optical computer vision monitoring to quantify component placement and disc eccentricity/misalignment.
3. **Automated Cell Cycling & Testing:**
   * Transfer to multi-channel potentiostats housed inside thermally controlled Binder climate chambers maintained strictly at $25^\circ\text{C}$.

---

## 3. Electrochemical Cycling Protocol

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

## 4. Hardware Control & Software Architecture

* **Cycling Hardware:**
  * 256 channels BioLogic MPG-2 potentiostat/galvanostat with Electrochemical Impedance Spectroscopy (EIS) capability.
  * 1,280 channels Neware WHW 200 L high-throughput battery cyclers.
* **Execution & Dispatch (`tomato`):** An open-source scheduler application that loads protocol JSON definitions and issues operational commands directly to cycler channels.
* **Data Parsing (`yadg`):** *Yet Another Data Grabber* extracts, harmonizes, and structures raw machine data files into unified tabular formats.
* **Workflow Automation & Provenance (`AiiDA` & `openBIS`):**
  * **AiiDA:** Serves as the high-level orchestration engine, automating job submission, processing execution graphs, and tracking data provenance.
  * **openBIS:** Acts as the decentralized laboratory database and repository for raw files and execution logs.

---

## 5. Output Data Streams & Ontological Standards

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

## 6. Part in the project 

### Real-to-sim
Initilly this data is used as test data in a model trained on simulated data ('22_empa_rocrate_sim_to_real' and '23_empa_soc_sweep'). 

### Future application 
The data will potenitally be used as training data. 