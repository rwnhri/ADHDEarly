# ADHDEarly – Early ADHD Screening System

This project presents a machine learning pipeline developed for early ADHD screening using behavioral task data.

## Dataset Source
The dataset used in this project was obtained from:

Dryad Digital Repository (Public Domain)  
"Wavelet variance coefficients of children and adolescents with and without ADHD"  
Published March 8, 2023

Dataset link:
https://doi.org/10.5061/dryad.d51c5b06x

Only the behavioral dataset (wVar_behav.xlsx) was used for analysis.

## Feature Engineering
Behavioral features were derived from raw task performance data, including:
- Accuracy variability across blocks
- Reaction time variability
- Block-to-block performance slope
- Speed-accuracy tradeoff ratio

These engineered indicators were used to capture behavioral stability and response efficiency patterns relevant to ADHD classification.

## Diagnostics
PCA analysis was performed to assess linear separability between ADHD and control participants. Results indicated overlapping class distributions, motivating the use of a non-linear classifier.


## Final Model
After diagnostics and hyperparameter tuning, the RBF-kernel SVM achieved:
- Accuracy: 73%
- F1-score: 0.70
- AUC: 0.81

## Note
The dataset is not included in this repository.
Please download it from the original source and place it as:

wVar_behav.xlsx
