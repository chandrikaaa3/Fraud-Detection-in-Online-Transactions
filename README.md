# Fraud-Detection-in-Online-Transactions
## Project Overview

This project focuses on detecting fraudulent financial transactions in highly imbalanced payment data containing over 6 million records. The study investigates whether feature engineering and ensemble learning methods can improve fraud detection performance without applying synthetic resampling techniques.

## Methodology

* Performed extensive Exploratory Data Analysis (EDA) to identify fraud patterns and inconsistencies in the dataset.
* Removed irrelevant features (`nameOrig`, `nameDest`, `isFlaggedFraud`).
* Handled latent missing values represented by zero balances.
* Engineered two domain-specific features:

  * `errorBalanceOrig`
  * `errorBalanceDest`

## Models Explored

* Random Forest Classifier
* XGBoost Classifier (selected as the final model)
* Considered imbalance handling techniques such as undersampling and SMOTE but found class-weighted XGBoost on the original data to perform best.

## Evaluation Metric

Due to severe class imbalance (~0.3% fraudulent transactions), Area Under the Precision-Recall Curve (AUPRC) was used instead of AUROC.

## Results

The final class-weighted XGBoost model achieved an AUPRC of **99.86%**, demonstrating excellent performance in identifying fraudulent transactions while preserving real-world class distributions.
