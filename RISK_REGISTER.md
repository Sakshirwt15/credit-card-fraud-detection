# Risk Register: Credit Card Fraud Detection Model

Status: **Implemented** = done in this repo's notebook. **Recommended** = not done here; would be required in a real deployment.

| # | Risk | Impact | Likelihood | Control | Status |
|---|---|---|---|---|---|
| 1 | Class imbalance makes accuracy misleading; fraud is missed | High: undetected fraud losses | High | Evaluate with PR-AUC, recall, precision, F1; compare resampling and class-weight approaches | Implemented |
| 2 | Data leakage inflates reported performance | High: false confidence | Medium | Split first; scaler and SMOTE fitted inside a pipeline on training data only; test set used once | Implemented |
| 3 | Duplicate rows appear in train and test | Medium: inflated test score | Medium | Duplicate check and removal before splitting | Implemented |
| 4 | Poor data quality (missing, negative or extreme values) | Medium | Low | Data-quality checks on missing values, negative amounts, class balance, amount distribution | Implemented |
| 5 | Threshold set arbitrarily (0.5) | High: wrong balance of missed fraud vs false alarms | High | Threshold chosen on validation set by recall target; cost-vs-threshold analysis | Implemented (costs illustrative) |
| 6 | Small number of fraud cases makes metrics unstable | Medium | High | Bootstrap 95% confidence intervals on precision and recall | Implemented |
| 7 | Model cannot be explained in business terms (anonymised features) | Medium: weak auditability, hard to handle disputes | High | Permutation importance; limitation documented in model card | Partly implemented |
| 8 | Random split overstates performance on future data (concept drift) | High | High | Time-based validation; drift monitoring of inputs and model scores | Recommended |
| 9 | Data not representative (2 days, 2013, Europe) | High | High | Re-validate on current data from the target institution | Recommended |
| 10 | False positives block genuine customers | Medium: customer friction, analyst workload | Medium | Human review of flagged transactions; track alert volume and precision | Recommended |
| 11 | Unfair outcomes for customer groups | Medium to High | Unknown | Fairness testing where demographic or proxy data is available | Recommended |
| 12 | Sensitive customer data exposure in real deployment | High | Low (dataset is anonymised) | Access controls, PII minimisation, audit logging | Recommended |
| 13 | Model degrades silently after deployment | High | Medium | Monitoring dashboard, retraining schedule, version control of model and threshold | Recommended |
