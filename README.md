# Genetic Disorder Prediction - Project Summary Report

## Summary

This project delivers a multi-output classification pipeline to predict:
- Genetic Disorder
- Disorder Subclass

After preprocessing and model training, both models were evaluated on a held-out validation split from labeled training data. Random Forest clearly outperformed Logistic Regression on ROC-AUC and is the recommended model for production use.

---

## Business Objective

1. Build a reliable predictive model for genetic disorder categories.
2. Compare model options using the same evaluation framework.
3. Report interpretable performance metrics for management review.
4. Produce deployment-ready model artifacts.

---

## Dataset

⚠️ Note: The original datasets used in this project are not included in the repository

### Dataset Description
- File names:
	- train_genetic_disorders.csv
	- test_genetic_disorders.csv
- Task: Multi-class classification of genetic disorder categories
- Target variable: Genetic Disorder / Disorder Subclass

### How to Obtain the Data
The dataset can be obtained from:
- Request access from the dataset owner.

### Expected Directory Structure
After placing the dataset locally:

data/
├── train_genetic_disorders.csv
└── test_genetic_disorders.csv

---

## Dataset and Split Strategy

### Raw Inputs
- Labeled training dataset: 22,083 rows
- Unlabeled production-style test dataset: 9,463 rows
- Model features used: 39

### Evaluation Design Update

The external test dataset does not contain ground-truth target labels, so direct evaluation on that file is not possible.

To ensure valid metric reporting, the notebook now uses:
- 80/20 split on labeled training data
- Train set: 17,666 rows
- Validation set: 4,417 rows
- Inference-only set: 9,463 rows (original test CSV)

This change enables full metric calculation and side-by-side model comparison.

---

## Methodology Summary

### Preprocessing
- Removed non-predictive columns.
- Imputed numerical fields with median.
- Imputed categorical fields with mode.
- Encoded categorical fields with LabelEncoder.
- Added handling for unseen categories in inference data.
- Removed/filled missing target values in labeled data.

### Modeling
- Random Forest (MultiOutputClassifier wrapper)
- Logistic Regression (MultiOutputClassifier wrapper)

### Evaluation Metrics
- Accuracy
- Precision (weighted)
- Recall (weighted)
- F1-score (weighted)
- ROC-AUC (primary metric; multi-class OvR)

---

## Results

## ROC-AUC (Primary KPI)

| Target | Random Forest | Logistic Regression |
|---|---:|---:|
| Genetic Disorder | 0.6776 | 0.5756 |
| Disorder Subclass | 0.7559 | 0.5560 |
| Average ROC-AUC | 0.7168 | 0.5658 |

Winner: Random Forest  
Average ROC-AUC improvement vs Logistic Regression: 0.1509

### Interpretation
- Random Forest shows good discriminative performance overall (average ROC-AUC > 0.70).
- Logistic Regression performs meaningfully lower on both targets.
- Recommendation: move forward with Random Forest as baseline production model.

---

## Side-by-Side Metrics Reporting

The notebook now includes:
- Full side-by-side comparison table for both models across all metrics.
- Per-target classification reports for both models.
- Side-by-side metric bar charts.
- ROC visualization.

These outputs are produced on the validation split (labeled holdout), ensuring all metric values are visible and reproducible.

---

## Feature Importance Highlights

Feature importance analysis from Random Forest indicates strong signal from:
- Patient ID
- Blood cell count (mcL)
- Patient First Name
- White blood cell count
- Parental age variables

Note: Identifier-like fields (such as Patient ID and name fields) ranking highly may indicate leakage risk and should be reviewed before production deployment.

---

## Artifacts Generated

### Models
- random_forest_model.pkl
- logistic_regression_model.pkl
- label_encoders.pkl

### Visual Outputs
- roc_curves.png
- metrics_comparison.png
- feature_importance.png

### Analysis
- genetic disorder prediction.ipynb
- PROJECT_SUMMARY.md

---

## Risks and Controls

| Risk | Impact | Mitigation |
|---|---|---|
| Unlabeled external test file | Medium | Evaluate on labeled validation split |
| Identifier leakage | High | Remove/ablate ID/name features and re-benchmark |
| Class imbalance | Medium | Continue weighted metrics; test rebalancing |
| Model drift in production | Medium | Add monitoring and retraining triggers |

---

