# Khetha Mutual – Milestone 2

## Project Overview

This project focuses on baseline modelling and cross-validation for Khetha Mutual's insurance claims data. It builds on the data preparation pipeline developed in Milestone 1.

The project establishes baseline model performance for fraud detection and claim cost prediction.

## Project Objectives

- Implement decision tree classification and regression.
- Implement binary and multinomial logistic regression support.
- Perform KFold and StratifiedKFold cross-validation.
- Control tree complexity using maximum depth, minimum samples split and cost-complexity pruning.
- Detect overfitting and underfitting.
- Visualise the top decision tree splits.
- Compare linear regression and decision tree performance.

## Repository Structure

| File | Description |
|---|---|
| khetha_baseline_models.py | Baseline modelling and validation engine |
| khetha_data_pipeline.py | Milestone 1 data preparation pipeline |
| claims_data.csv | Insurance claims dataset |
| fraud_labels.csv | Fraud labels dataset |
| vehicles.csv | Vehicle information |
| policyholders.csv | Policyholder information |
| geographic_risks.csv | Geographic risk information |
| config.json | Project configuration |
| requirements.txt | Required Python libraries |
| classification_tree_top_splits.png | Classification tree visualisation |
| regression_tree_top_splits.png | Regression tree visualisation |
| .gitignore | Excludes unnecessary files |

## Installation

Install the required dependencies:

`pip install -r requirements.txt`

## How to Run

Execute the main script:

`python khetha_baseline_models.py`

## Baseline Model Results

| Model | Validation Mean | Standard Deviation |
|---|---:|---:|
| Default Decision Tree Classifier | 0.5165 | 0.0102 |
| Logistic Regression | 0.6430 | 0.0304 |
| Default Decision Tree Regressor | -0.8659 | 0.2412 |
| Linear Regression | 0.1816 | 0.0195 |
| Decision Tree Regressor (Depth 5) | 0.1325 | 0.0314 |

Classification models were evaluated using balanced accuracy, while regression models were evaluated using the R² score.

## Key Findings

- Logistic regression performed better than the default decision tree classifier.
- Unrestricted decision trees showed signs of overfitting.
- Tree complexity controls reduced overfitting but did not always improve validation performance.
- Linear regression performed better than the default decision tree regressor.
- Fraud data showed significant class imbalance, with a minority class of 4.63%.
- Further model improvements are required in subsequent milestones.

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Visual Studio Code
- Git and GitHub

## Validation Status

The main script executed successfully, including cross-validation, pruning, diagnostic logging and tree visualisation.

Multinomial classification is supported but has not been independently tested. Claim subsets were compared by claim type, although their non-linearity has not been confirmed.

Official autograder assessment is pending.

## Conclusion

Milestone 2 establishes baseline predictive performance and identifies areas for improvement through model evaluation and complexity control.
