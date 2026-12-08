# Divorce Analysis

Changes in socioeconomic characteristics associated with recent divorce in the United States, 2008, 2016 and 2024 (CMPT 455 Data Mining final project).

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/14AV3HZEaLGhunNK8dtPpr9SdcJqDzbkY#scrollTo=dz2pXAurijxF)

## What it does

One notebook, run top to bottom. It reads the cleaned data once (`divorce_cleaned.csv`), builds a shared feature matrix and shared samples, and runs every method on the same data:

- **Cluster analysis:** k-means, EM mixture model, DBSCAN
- **Outlier detection:** cluster-based, extreme value (EM), LOF
- **Feature selection and classification:** logistic regression, decision tree, XGBoost
- **Tuning:** random search for XGBoost, cross-validated PR-AUC

## How to run

1. Open the notebook with the Colab button above.
2. Run the first code cell. It downloads the data from Google Drive to `/content/divorce_cleaned.csv`.
3. Run the remaining cells in order (Runtime, then Run all).

The data file is on Google Drive and is downloaded automatically with `gdown`. The Drive file must be shared as "Anyone with the link".

## Note on reduced settings

The results in the report come from the full run on a local machine. This Colab version uses smaller samples (for example `SAMPLE_EVERY = 50`, `CS_PER_YEAR = 3,000`) so it fits Colab's RAM and time limits, so numbers and figures may differ somewhat. The full list of changed settings is in the disclaimer at the top of the notebook.
