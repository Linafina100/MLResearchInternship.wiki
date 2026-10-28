# Aim and objective
This research internship have investigated if a machine learning model can identify battery chemistry from partial discharge curves. 
* **Phase 1**: In the first phase of the project, during model development, a machine learning model was trained to distinguish between Lithium Iron Phosphate (LFP) and Nickel Manganese Cobalt (NMC) battery chemistries using simulated data, specifically focusing on only the final parts of discharge curves. 
* **Phase 2**: In the second phase of the project, experimental validation was introduced. The machine learning model was trained on simulated data and then evaluated of real, experimental, open-source data. This step assessed the transferability from simulated to experimental data. 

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
