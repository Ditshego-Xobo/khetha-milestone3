# Khetha Mutual – Milestone 3

## Project Overview

This project focuses on ensemble learning, hyperparameter optimisation and nested cross-validation for insurance fraud detection.

It integrates the data preparation pipeline from Milestone 1 and the baseline models from Milestone 2 to improve predictive performance and model generalisation.

## Project Objectives

- Implement Random Forest, Gradient Boosting and AdaBoost.
- Evaluate Random Forest using Out-of-Bag (OOB) scoring.
- Implement early stopping using staged predictions.
- Track AdaBoost estimator weights and errors.
- Diagnose bias and variance to select suitable ensemble strategies.
- Implement Grid Search and Randomized Search.
- Perform Bayesian optimisation using Optuna.
- Implement nested cross-validation to prevent data leakage.
- Calculate 95% confidence intervals.

## Repository Structure

| File | Description |
|---|---|
| khetha_ensemble_optimizer.py | Ensemble training and optimisation engine |
| khetha_baseline_models.py | Milestone 2 baseline modelling engine |
| khetha_data_pipeline.py | Milestone 1 data preparation pipeline |
| claims_data.csv | Insurance claims dataset |
| fraud_labels.csv | Fraud labels dataset |
| vehicles.csv | Vehicle information |
| policyholders.csv | Policyholder information |
| geographic_risks.csv | Geographic risk information |
| config.json | Project configuration |
| requirements.txt | Required Python libraries |
| .gitignore | Excludes unnecessary files |

## Installation

Install the required dependencies:

`pip install -r requirements.txt`

## How to Run

Execute the main script:

`python khetha_ensemble_optimizer.py`

## Dataset Summary

| Description | Value |
|---|---:|
| Total records | 10,000 |
| Training records | 8,000 |
| Testing records | 2,000 |
| Fraud cases | 463 |
| Non-fraud cases | 9,537 |
| Minority class percentage | 4.63% |
| Class imbalance ratio | 20.60:1 |

## Baseline and Ensemble Results

| Model | CV Balanced Accuracy |
|---|---:|
| Decision Tree | 51.65% |
| Logistic Regression | 64.30% |
| Random Forest | 50.20% |
| Gradient Boosting | 49.99% |
| AdaBoost | 50.00% |

## Hyperparameter Optimisation Results

| Search Method | Best CV Score |
|---|---:|
| Grid Search | 64.42% |
| Randomized Search | 64.31% |
| Bayesian Optimisation | 64.81% |

Bayesian optimisation achieved the highest tuning score and was selected for final model training.

## Nested Cross-Validation Results

| Outer Fold | Balanced Accuracy |
|---|---:|
| Fold 1 | 62.35% |
| Fold 2 | 58.50% |
| Fold 3 | 64.95% |
| Fold 4 | 66.73% |
| Fold 5 | 69.07% |

- Mean balanced accuracy: 64.32%
- Approximate 95% confidence interval: 59.26%–69.38%
- Outer folds: 5
- Inner folds: 3

## Final Model Performance

- Selected optimisation method: Bayesian Optimisation
- Number of estimators: 41
- Maximum depth: 4
- Minimum samples split: 2
- Cost-complexity alpha: 0.0002915443
- Final held-out test balanced accuracy: **66.21%**

## Key Findings

- The baseline decision tree demonstrated significant overfitting.
- Random Forest was recommended based on the high-variance diagnosis.
- Untuned ensemble models struggled with the imbalanced fraud dataset.
- Hyperparameter optimisation improved Random Forest performance.
- Bayesian optimisation achieved the highest tuning score.
- Nested cross-validation provided a separate evaluation of the Random Forest grid-search procedure.
- Balanced accuracy was used because of the significant class imbalance.

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn 1.8.0
- SciPy 1.16.3
- Optuna 5.1.0
- Matplotlib
- Visual Studio Code
- Git and GitHub

## Validation Status and Limitations

The main script executed successfully, including ensemble training, hyperparameter searches, nested cross-validation and final test evaluation.

The confidence interval is approximate. AdaBoost tracks estimator weights and errors rather than individual sample weights. Noise tolerance logic supports a supplied noise estimate.

Gradient Boosting uses staged prediction monitoring followed by refitting at the selected iteration.

Official autograder assessment is pending.

## Conclusion

Milestone 3 demonstrates how ensemble learning and hyperparameter optimisation can improve fraud detection performance while maintaining proper separation between model training, tuning and evaluation.
