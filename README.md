# Predicting Home Ownership using the 2023 CPS-FSS Dataset
### Kaushik Suryanarayanan

## Project Purpose
This project seeks to predict home-ownership using several demographic and food insecurity measures, comparing performance across various models. To achieve this, three machine learning algorithms were selected and implemented using R.

## Data Source
[FSS 2023 CPS Supplement](https://census.gov/data/datasets/time-series/demo/cps/cps-supp_cps-repwgt/cps-food-security.html#cpssupps)

## Packages used
- tidyverse
- data.table
- gt
- tidymodels
- bonsai
- future
- recipes
- viridis
- patchwork

## Highlights
- Extensive Data Cleaning and Transformation of missing and linked categorical/numerical variables.
- Three models (Gradient Boosting Machine, Support Vector Machine, and Logistic Regression).
    - Applied Principal Component Analysis (PCA) for the SVM.
    - Applied Elastic Net to our Logistic Regression.
    - VFold cross-validation for improved tuning parameters.

## Model Evaluation
Evaluated all three models with ROC-AUC (unbalanced outcome variable)
Compared train/test performance as well as evaluated on each cross-validation fold.
Overall, best performing model is GBM.

## How to access/replicate
Much of the analysis is quite computationally heavy (particularly SVM). To replicate analysis, download the FSS_Home_Ownership_Project.qmd and the Models folder. 

### Full Writeup:
[HTML](https://mascot2018.github.io/FSS-Home-Ownership-Prediction-Project/index.html)
[PDF](https://github.com/Mascot2018/FSS-Home-Ownership-Prediction-Project/blob/master/index.pdf)
