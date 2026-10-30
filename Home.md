# Aim and Objective

This research internship investigated whether a machine learning model can identify battery chemistry from partial discharge curves. 

* **Phase 1 (Model Development):** A machine learning model was trained to distinguish between Lithium Iron Phosphate (LFP) and Nickel Manganese Cobalt (NMC) battery chemistries using simulated data, specifically focusing on the final segments of discharge curves.
* **Phase 2 (Experimental Validation):** The model trained on simulated data was evaluated on real, open-source experimental data to assess transferability from simulation to physical battery cells (Sim-to-Real transfer).

---

## Why Partial Discharge (Low Initial SOC) Matters

In real-world recycling, sorting, and second-life applications, batteries typically arrive at the facility with arbitrary, unknown charge states—frequently within the low-SOC zone (30% or lower). 

Relying on partial discharge curves presents a major engineering challenge due to both voltage curve convergence and a lack of robust partial-profile data. Successfully classifying chemistry from partial, low-SOC profiles is therefore critical to making automated sorting pipelines commercially and practically valuable.

---

## Key Findings

<figure>
  <img width="576" height="353" alt="Sim-to-Real Transferability Performance" src="https://github.com/user-attachments/assets/034ef29b-2c14-4037-ad22-72df544f25f8" />
<br>
  <figcaption><em><b>Figure 1:</b> Sim-to-Real classification performance showing model generalization down to an initial SOC threshold of 0.05.</em></figcaption>
</figure>

* **High Sim-to-Real Transferability:** Machine learning models trained exclusively on simulated discharge data successfully generalize to physical, experimental open-source EMPA battery cells.
* **Operational Threshold (Low-SOC Zone):** Chemistry sorting remains extremely reliable for all investigated initial SOC points, all the way down to the lowest starting point of 0.05.

<figure>
  <img width="436" height="282" alt="Generalization Across Multiple Datasets" src="https://github.com/user-attachments/assets/f1454cc0-5867-477a-a081-0aff363d24a0" />
<br>
<em><b>Figure 2:</b> Model accuracy across multiple datasets. Accuracy drops significantly past 50% remaining charge due to dataset variation.</em>

* **Generalization to Several Datasets:** The model generalizes well across several experimental datasets simultaneously, but accuracy drops significantly after 50% remaining charge. This is due to large variations between the open-source datasets.

---

## How to Run

For setup and execution details, see the [`README.md`](https://github.com/Linafina100/MLResearchInternship) in the root directory.

## Limitations 
The most prominent limitation of this project was the lack of standardized open-source battery data. Due to this, the models showed poor generalization across datasets at initial SOC levels below 50%. However, limited computational resources prevented further investigation into whether larger training datasets could improve this generalization. The last part of the project therefore focused on optimizing the model for the largest dataset, EMPA. This dataset differs from Stena’s industrial data, which later could affect model performance. 

One limitation in this project is that the test data used represent batteries undergoing continuous discharge truncated at different SOCs. The simulated data is produced likewise to enable sim-to-real transferability. However, batteries arriving at Stena Recycling are expected to be in a rested state at varying initial SOC levels. These differences may limit how well the models transfer to industrial applications. 

## Future Outlook
Building on the established sim-to-real transfer pipeline, several technical and operational outlooks can be implemented. 

One objective is the development of a diagnostic hardware unit with a graphical user interface. This system would interact with incoming packs/cells/modules, execute a  non-destructive discharge pulse (low C-rate), compute dV/dQ and render a classification instantaneously. The mechanism could be as simple as a multimeter coupled with a resistor which outputs directly into the ML-pipeline. This classification could for example be colorcoded so that a NMC battery triggers a red light and LFP a green, and if the chemistry can't be determined it could show a blinking yellow light. The batteries can then be placed in a bin with the corresponding color. The system could also show time vs accuracy so that the user (or a predetermined threshold) can stop the analysis when the accuracy is high enough to save time. 

While binary classification of LFP and generic NMC successfully prevents cross-contamination during black mass recovery, extending the framework to differentiate among specific NMC stoichiometries (such as NMC111, NMC622, and NMC811) as well as nickelcobaltaluminium (NCA) compositions could be another future outlook for this project. This could allow recyclers to optimize downstream metal extraction streams according to precise transition metal market values. Achieving multi-variant classification, however, requires a significantly broader and more varied training. Because open source cycling datasets covering diverse commercial cathode variants remain scarce, the flexibility of the simulate_batteries.py script becomes very useful. By integrating verified thermodynamic and kinetic parameter sets into PyBaMM, while varying temperature and aging mechanisms, the synthetic pipeline could possibly generate the nuanced differential voltage features needed to distinguish phase transitions without relying on extensive physical testing processes.

Generalizing a single model across different datasets and testing protocols is currently a challenge. Accessing larger industrial datasets could potentially address this limitation by exposing the model to a wider variety of real-world variances, which might prevent them from overfitting to specific laboratory conditions. Additionally, with greater computational resources, simulating vastly more data could further improve the model generalizability. By generating a broader, more continuous spectrum of degradation states and parameter combinations, these expanded simulations might help the models better identify fundamental chemistry profiles regardless of the testing environment.

## Conclusions
This project developed and evaluated a machine learning pipeline to identify lithium ion battery chemistry for industrial recycling. By combining electrochemical simulations in PyBaMM with differential voltage analysis (dV/dQ), the pipeline uses simulated data to train models that can be tested on real battery measurements. This approach avoids the need to open battery casings or rely on slow access to battery information.

When tested on the EMPA dataset, models trained only on simulated discharge curves achieved strong results on real data. XGBoost, Random Forest, and Multilayer Perceptron achieved balanced accuracies between 96.9% and 99.1% across different states of charge (SOC), including levels as low as 0.05. 

However, the project had several limitations. The lack of standardized open source battery data made it difficult to generalize across datasets, particularly below 50% SOC. As a result, later experiments focused mainly on the EMPA dataset. However, this laboratory data differs from Stena Recycling's industrial data, where aged batteries are expected to arrive in a rested state prior to testing. In contrast, the current model uses continuous discharge curves truncated at varying SOC levels to allow sim-to-real transferability.

Extending the work of this project could include developing a low-cost diagnostic hardware tool for real-time visual sorting, expanding simulations to classify specific NMC stoichiometries, and using larger datasets to improve model generalizability to a wider variety of real-world variances. Overall, this project demonstrates the potential of simulated data to address the shortage of experimental data when training machine learning models and provide a foundation for fast, non-destructive battery classification in industrial recycling.

## Wiki Contents

The wiki chapters document technical challenges encountered throughout the project lifecycle and the methodologies used to overcome them:

* 01 Main pipeline
* 02 Experimental data testing
* 03 Constant current pipeline
* 04 Experiments 20–21: Improving sim to real transfer
* 05 Generalising over Multiple Experimental Datasets
* Data
* Handling Missing Data (NaNs)
* Voltage Cutoff and Termination Artifact Experiments