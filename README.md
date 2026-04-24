# Predictive Maintenance of Wind Turbines: Remaining Useful Life Estimation

## Project Overview
This project focuses on enhancing the reliability of wind energy systems by developing a predictive maintenance framework. The goal is to estimate the Remaining Useful Life (RUL) of critical components, allowing for proactive maintenance and reducing unplanned downtime.

## Technical Methodology
The framework implements a hybrid Deep Learning architecture designed to handle complex industrial SCADA data:

* **Hybrid Architecture:** Combines spatial feature extraction and temporal sequence modeling along with dynamic feature weighting.
* **Feature Optimization:** Uses Binary Particle Swarm Optimization to select the most critical sensor signals, reducing noise and improving model efficiency.
* **Optimization:** Leverages Bayesian Optimization for fine-tuning hyperparameters.

## Key Results
Evaluated on an Open Access Dataset, the model demonstrated high precision in predicting component failure:
* **R² Score:** 0.9970 (indicating an extremely high correlation with actual degradation).
* **RMSE:** 9.3 hours (a significant improvement over standalone models).

## Tech Stack
* **Language:** Python
* **Libraries:** TensorFlow/Keras, Scikit-learn, Scikit-optimize, Pandas, NumPy
* **Tools:** Jupyter Notebook / Google Colab (GPU-accelerated)

## Confidentiality & Access
The source code and thesis report are kept private to protect unpublished research.
