# -MP-GAN-PINN-Rock-Slope-Stability-
Multi-Physics GAN-PINN Framework for Carbonate Rock Slope Stability, Hydromechanical Degradation, and Field Validation
This repository contains the primary Google Colab notebook and field validation residual dataset supporting the study on multi-physics generative adversarial and physics-informed neural network (MP-GAN-PINN) modeling for rock slope stability, hydromechanical degradation under rainfall/climate forcing, interpretability (SHAP), and field validation.
Repository Contents
Copy_of_PINN_Slope_stability (3).ipynb — End-to-end Python/Google Colab workflow covering MP-GAN-PINN training and physics-constrained data augmentation, factor-of-safety (FoS) prediction, physical residual diagnostics, SHAP feature attribution, and rainfall-driven hydromechanical stability evaluation. 
yemen_six_residuals.csv — Physical residual diagnostics (r_mc, r_hb, r_total, and related evaluation metrics) for the Yemeni field validation dataset (N = 7, with 6/7 stability classification agreement at FoS < 1.0). 
LICENSE — Repository usage and distribution license (MIT License). 
README.md — Project overview and documentation. 
Supporting Datasets & Reproducibility
The integrated workflows reference the multi-site quarry datasets (Global_Quarries_PINN_Dataset.csv and Global_Quarries_PINN_Database.xlsx), hydrometeorological/rainfall inputs (including NASA POWER records), and Yemeni field observations (Yemen_Real_Data, N = 7). All reported accuracy metrics (RMSE, R²), stability classifications (FoS < 1.0), physical residual values, and hydromechanical sensitivity results are generated from these modeling pipelines.
Citation & Contact
If you use the code, structure, or residual diagnostics from this repository in academic work, please cite the accompanying manuscript and link to this repository ([https://github.com/mohamran829-ship-it/-MP-GAN-PINN-Rock-Slope-Stability](https://github.com/mohamran829-ship-it/-MP-GAN-PINN-Rock-Slope-Stability)).
