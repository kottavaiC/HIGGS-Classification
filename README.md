# HIGGS-Classification
Classification of signal and background events in simulated high-energy particle collisions.

## Required Libraries
numpy
pandas
matplotlib
seaborn
scikit-learn
xgboost
joblib
notebook

## Instructions for Running the Code
1. Clone/download this repository.
2. Download `HIGGS.csv.gz` from the UCI Machine Learning Repository.
3. Update `DATA_PATH` in the notebook (under Global Settings) to point to the downloaded dataset.
5. Open the notebook using Jupyter Notebook.
6. Run all cells sequentially.

## Dataset
This project uses the [UCI HIGGS dataset](https://archive.ics.uci.edu/dataset/280/higgs).

## Notebook Organization
1. Global Settings --> (Imports, Constants, Seaborn Settings)
2. Exploratory Data Analysis
3. Baseline Models
4. Experiment 1: Hyperparameter Optimization
5. Experiment 2: Data Scaling
6. Experiment 3: Low-Level vs. High-Level Features
7. Final Models
