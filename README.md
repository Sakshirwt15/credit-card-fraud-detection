# Credit Card Fraud Detection: Model, Validation and Risk Assessment

A machine learning project that detects fraudulent card transactions in a highly imbalanced dataset (about 0.17% fraud), and documents the model the way a risk reviewer would want it: data-quality checks, leakage controls, validation, a justified decision threshold, explainability limits and a risk register.

## Problem

Fraud is rare, so accuracy is misleading: predicting "legitimate" every time scores about 99.83% accuracy and catches no fraud. This project evaluates models with **PR-AUC, recall, precision, F1 and ROC-AUC**, and treats the decision threshold as a business choice between missed fraud and blocked genuine customers.

## Dataset

[Kaggle: Credit Card Fraud Detection](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud): 284,807 transactions by European cardholders over two days in September 2013, 492 of them fraud (0.172%). Features: `Time`, `Amount`, `V1`..`V28` (anonymised PCA components) and `Class`. The CSV is not included in this repo (size); download it and place it next to the notebook.

## Approach

| Step | What was done | Why |
|---|---|---|
| Data quality checks | Missing values, negative amounts, duplicate rows, class balance | Weak data silently weakens results |
| Duplicate removal | Exact duplicates removed **before** the split | The same row must not appear in both train and test |
| Split | 50% train / 25% validation / 25% test, stratified | Same fraud rate in every part; test set kept untouched until the end |
| Features | `Time_Difference` (seconds since previous transaction), `Amount` and `Time_Difference` scaled with `RobustScaler` | Scaling matters for distance-based SMOTE and for logistic regression |
| Leakage control | Scaler and SMOTE sit inside a pipeline, fitted on training data only | Validation and test data never influence preprocessing |
| Models | Logistic Regression (with and without SMOTE), Random Forest + SMOTE, HistGradientBoosting with class weights | Compare imbalance-handling approaches across classifier types |
| Model selection | Highest PR-AUC on the validation set | Test set not used for any decision |
| Threshold | Highest precision subject to recall >= 0.80 on validation; cost-vs-threshold view with illustrative costs | Threshold is a business trade-off, not 0.5 |
| Final test | One evaluation with bootstrap 95% confidence intervals | Only about a hundred fraud cases in test, so one number is uncertain |
| Explainability | Permutation importance | Shows what the model relies on (see limits below) |

## Results

Selected model: **Random Forest + SMOTE** (highest validation PR-AUC). 1,081 exact duplicate rows were removed, leaving 283,726 transactions (473 fraud). Split: 141,862 train / 70,932 validation / 70,932 test.

**Validation comparison**

| Model | PR-AUC | ROC-AUC |
|---|---:|---:|
| Random Forest + SMOTE | 0.7462 | 0.9777 |
| Logistic Regression (no resampling) | 0.7420 | 0.9755 |
| Logistic Regression + SMOTE | 0.7059 | 0.9551 |
| HistGradientBoosting (class weights) | 0.6769 | 0.9447 |

The top two models are very close (0.746 vs 0.742). With only about a hundred fraud cases in validation, this gap is within noise, so the choice of Random Forest is a rule-based pick, not proof that it is clearly better.

**Final test performance** (threshold = 0.5998, chosen on validation: highest precision with recall >= 0.80)

| Metric | Value | 95% CI |
|---|---:|---|
| Precision | 0.7581 | 0.679 to 0.830 |
| Recall | 0.7966 | 0.722 to 0.870 |
| F1 | 0.7769 | |
| PR-AUC | 0.7628 | |
| ROC-AUC | 0.9796 | |

Confusion matrix (test): TP 94, FP 30, FN 24, TN 70,784. Test recall (0.797) is slightly below the 0.80 validation target, which is within the confidence interval. The threshold that minimises the illustrative cost (0.587) is close to the chosen one (0.600). Charts are saved in `results/`.

**Most influential inputs (permutation importance):** V3, V4, V14, V12, V11. These are anonymised PCA components, so they cannot be mapped to business meaning.

## Documents

* [`MODEL_CARD.md`](MODEL_CARD.md): intended use, data, metrics, limitations
* [`RISK_REGISTER.md`](RISK_REGISTER.md): risks, impact and controls (implemented vs recommended)

## Limitations

* Random split, not time-based; fraud patterns drift, so real validation should use later periods.
* Data covers two days in 2013 from European cardholders; it may not represent other regions or years.
* Features are anonymised, so explanations cannot be tied to business meaning.
* Cost values are illustrative assumptions, not real business costs.

## How to run

```bash
pip install -r requirements.txt
jupyter notebook fraud_detection.ipynb   # run all cells top to bottom
```

Outputs are written to `results/` (`metrics.json`, charts, `fraud_model.joblib`).

## Author

**Sakshi Rawat**

GitHub: [@sakshirwt15](https://github.com/sakshirwt15)