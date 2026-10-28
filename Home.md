# Aim and objective
This research internship have investigated if a machine learning model can identify battery chemistry from partial discharge curves. 
* **Phase 1 (Model Development)**: A machine learning model was trained to distinguish between Lithium Iron Phosphate (LFP) and Nickel Manganese Cobalt (NMC) battery chemistries using simulated data, specifically focusing on the final segments of discharge curves.
* **Phase 2 (Experimental Validation)**: The model trained on simulated data was evaluated on real, open-source experimental data to assess transferability from simulation to physical battery cells (Sim-to-Real transfer).



## Why partial discharge (Low initial SOC) matters 
In real-world recycling, sorting, and second-life applications, batteries most often arrive at the facility with arbitrary, unknown charge states. Often, the charge state is within the low-SOC zone, such as 30% or lower. 

Relying on partial discharge curves presents a major engineering challenge due to both voltage curve convergence and lack of robust partial-profile data. Successfully classifying chemistry from partial, low-SOC profiles, is therefore critical for making automated sorting pipelines commercially and practically valuable. 


# How to run
For how to run, see README.md in root (https://github.com/Linafina100/MLResearchInternship)

## Key findings:
<img width="576" height="353" alt="image" src="https://github.com/user-attachments/assets/034ef29b-2c14-4037-ad22-72df544f25f8" />
* High Sim-to-Real Transferability: The machine learning models trained exclusively on simulated discharge data successfully generalize to physical, experimental open-source EMPA battery cells 
* Operational Threshold (Low-SOC Zone): Chemistry sorting remains extremely reliable for all investigated initial SOC points (all the way down to the lowest SOC starting point of 0.05. 

<img width="436" height="282" alt="image" src="https://github.com/user-attachments/assets/f1454cc0-5867-477a-a081-0aff363d24a0" />


* Generalisation to several datasets: The model can generalise well on several experimental datasets simultaineously, but after 50% remaining charge, accuracy drops significantly. This is due to the large varaitino between the used open source datasets. 


## Wiki contents
The wiki chapters contain problems we have occured along the project, and how those have been overcome. 
* 01 Main pipeline
* 02 Experimental data testing
* 03 Constant current pipeline
* 04 Experiments 20–21: Improving sim to real transfer
* 05 Generalising over Multiple Experimental Datasets
* Data
* Handling Missing Data (NaNs)
* Voltage Cutoff and Termination Artifact Experiments

## Future work
add from rapport stena when done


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
  <figcaption><em><b>Figure 1:</b> Sim-to-Real classification performance showing model generalization down to an initial SOC threshold of 0.05.</em></figcaption>
</figure>

* **High Sim-to-Real Transferability:** Machine learning models trained exclusively on simulated discharge data successfully generalize to physical, experimental open-source EMPA battery cells.
* **Operational Threshold (Low-SOC Zone):** Chemistry sorting remains extremely reliable for all investigated initial SOC points, all the way down to the lowest starting point of 0.05.

<figure>
  <img width="436" height="282" alt="Generalization Across Multiple Datasets" src="https://github.com/user-attachments/assets/f1454cc0-5867-477a-a081-0aff363d24a0" />
  <figcaption><em><b>Figure 2:</b> Model accuracy across multiple datasets. Accuracy drops significantly past 50% remaining charge due to dataset variation.</em></figcaption>
</figure>

* **Generalization to Several Datasets:** The model generalizes well across several experimental datasets simultaneously, but accuracy drops significantly after 50% remaining charge. This is due to large variations between the open-source datasets.

---

# How to Run

For setup and execution details, see the [`README.md`](https://github.com/Linafina100/MLResearchInternship) in the root directory.

---

## Wiki Contents

The wiki chapters document technical challenges encountered throughout the project lifecycle and the methodologies used to overcome them:

* **01 Main Pipeline**
* **02 Experimental Data Testing**
* **03 Constant Current Pipeline**
* **04 Experiments 20–21:** Improving Sim-to-Real Transfer
* **05 Generalising Over Multiple Experimental Datasets**
* **Data:**
  * Handling Missing Data (`NaN`s)
  * Voltage Cutoff and Termination Artifact Experiments

---

## Future Work

*TODO: Add future work section from the Stena report upon completion.*
