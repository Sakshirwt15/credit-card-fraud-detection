# Model Card: Credit Card Fraud Detection

## Model details
* **Type:** Random Forest with SMOTE oversampling (scikit-learn / imbalanced-learn pipeline: RobustScaler, optional SMOTE, classifier)
* **Output:** probability that a transaction is fraudulent, converted to a flag using a threshold of 0.5998
* **Artifacts:** `results/fraud_model.joblib` (pipeline, threshold, feature list)

## Intended use
* **Intended:** learning and demonstration of imbalanced classification, validation and model-risk documentation; a first-pass scoring component whose flagged transactions would be **reviewed by a human analyst**.
* **Not intended:** automatic blocking of customers without review; use on data from other regions, periods or card networks without re-validation.

## Data
* Kaggle Credit Card Fraud Detection dataset: 284,807 transactions, 492 fraud (0.172%), European cardholders, September 2013.
* Features `V1`..`V28` are anonymised PCA components; `Time` and `Amount` are original.
* Duplicate rows removed before splitting (count in `metrics.json`: 1,081 duplicates removed, 283,726 rows and 473 fraud cases used).
* Split 50/25/25 (train/validation/test), stratified; test set used once.

## Evaluation
| Metric (test) | Value | 95% CI |
|---|---:|---|
| Precision | 0.7581 | 0.679 to 0.830 |
| Recall | 0.7966 | 0.722 to 0.870 |
| F1 | 0.7769 | |
| PR-AUC | 0.7628 | |
| ROC-AUC | 0.9796 | |

Confusion matrix (test, 70,932 transactions, 118 fraud): TP 94, FP 30, FN 24, TN 70,784.

**Model comparison (validation PR-AUC):** Random Forest + SMOTE 0.7462, Logistic Regression 0.7420, Logistic Regression + SMOTE 0.7059, HistGradientBoosting 0.6769. The top two are within noise of each other.

Test recall (0.797) is slightly below the 0.80 validation target; this is within the confidence interval.

Threshold chosen on validation data: highest precision subject to recall >= 0.80. Cost view uses **illustrative** costs (missed fraud = 100, false alarm = 5), which are assumptions.

## Limitations
1. **Random split, not time-based.** Fraud behaviour changes over time; performance on future data is likely lower than reported.
2. **Narrow data.** Two days, one region, 2013.
3. **Anonymised features.** Importance scores cannot be explained in business terms, which limits usefulness for audit or customer disputes.
4. **Few fraud cases in test set** (about a hundred), so metrics carry wide uncertainty; see confidence intervals.
5. **Top two models score very close on validation PR-AUC** (0.746 vs 0.742), so with this few fraud cases the model choice is not strongly supported by the data.
6. **Threshold depends on costs** that were assumed, not measured.
7. **Not tested for fairness or bias** across customer groups: no demographic information is available.

## Recommendations before any real use
* Re-validate on a time-based split and on current data from the target institution.
* Replace illustrative costs with real ones and re-select the threshold.
* Monitor precision, recall, alert volume and input distributions (drift) over time; retrain on a schedule or on drift triggers.
* Keep a human in the loop for flagged transactions and log every decision for audit.
* Build explanations on the original named features.