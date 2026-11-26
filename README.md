# Machine Learning Survival Models versus the Cox Proportional Hazards Model for Predicting Infant Mortality in South Africa

Code accompanying the article "Machine Learning Survival Models versus the Cox Proportional Hazards Model for Predicting Infant Mortality in South Africa: Evidence from the 2016 Demographic and Health Survey" by Tshisikule, Chagwiza, Mulaudzi and Bere (2026), prepared for the journal *Stats*.

## What this repository contains

The notebook `notebook.ipynb` reproduces every result in the article: data preparation, mother-grouped and event-stratified cross-validation, the five survival models (Cox proportional hazards, random survival forest, XGBoost survival, DeepSurv and survival support vector machine), performance evaluation (concordance index, time-dependent AUC, integrated Brier score), calibration, risk stratification, permutation importance and the sensitivity analysis without birth position. The compiled article is included as a PDF.

## Repository structure

```
.
├── notebook.ipynb                  Full analysis code
├── requirements.txt                Python packages used
├── Article Tshisikule et al (2026).pdf   Compiled article
├── Datasets/
│   └── README.md                   How to obtain the SADHS 2016 data
└── README.md
```

## Data

The analysis uses the birth recode file (ZABR71FL) of the 2016 South Africa Demographic and Health Survey. The DHS Programme does not allow its survey files to be redistributed, so the data are not stored in this repository. To reproduce the results, register at https://dhsprogram.com/data/, request access for South Africa 2016, download the birth recode file in Stata or SPSS format, and place it in the `Datasets/` folder. Update the file path at the top of the notebook if you use a different file name.

## Method summary

The outcome is time to death within the first 11 completed months of life, with children alive at interview treated as censored. Ten predictors are used: region, type of residence, education, ethnicity, household wealth, marital status, working status, medical aid coverage, household size and birth position. Mothers, not births, are split into an 80% training and 20% test partition, and five-fold cross-validation within the training partition is grouped by mother and stratified on the event indicator. All hyperparameters are tuned in nested loops, and the test partition is used only to confirm the cross-validated findings.

## Main findings

All five models showed modest discrimination, with cross-validated concordance indices between 0.60 and 0.63. XGBoost ranked first (0.630), followed by DeepSurv (0.627) and the Cox model (0.626), but these differences were not statistically significant. No model reduced the integrated Brier score by more than 0.6% relative to a covariate-free benchmark. Without birth position, the Cox model ranked first.

## Requirements

Python 3.10 or later. Install the packages with:

```
pip install -r requirements.txt
```

The DeepSurv tuning step is the slowest part of the notebook. Reduce the number of Optuna trials or the number of inner folds to shorten the run.

## Citation

Tshisikule, O., Chagwiza, W., Mulaudzi, T.B. and Bere, A. (2026) 'Machine learning survival models versus the Cox proportional hazards model for predicting infant mortality in South Africa: evidence from the 2016 Demographic and Health Survey', *Stats*.

## Funding

This research was funded by the National Research Foundation (NRF) of South Africa.

## Contact

Ompha Tshisikule, Department of Mathematical and Computational Sciences, University of Venda.
