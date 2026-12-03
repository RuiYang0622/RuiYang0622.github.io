# Predicting Bank Marketing Campaign Success Using Deep Neural Networks

**Individual project · MGSC 673 · McGill University · 2026**

## Business question

Can historical customer and prior-contact information help a bank prioritize customers for term-deposit marketing? This project examines **retrospective predictive ranking**, not realized marketing uplift or a deployable financial decision system.

## Dataset and methodology

- Used the public **UCI Bank Marketing** data set: 45,211 observations and an 11.70% subscription rate.
- Excluded predictors unavailable before the current marketing contact to reduce leakage.
- Preprocessed retained numeric and categorical features using a train-only pipeline, yielding 34 encoded inputs.
- Trained a PyTorch multilayer perceptron and compared it with a logistic-regression baseline on a stratified held-out test set.
- Examined ranking performance with ROC-AUC, average precision, and several hypothetical outreach budgets.

## Retrospective results

| Metric | Result |
| --- | ---: |
| Test ROC-AUC | 0.7320 |
| Test average precision | 0.3620 |
| Test F1 at validation-selected threshold | 0.3970 |
| Historical subscribers captured by top 20% of model scores | 49.9% |
| Lift over random selection at 20% budget | 2.49× |

**Important limitation:** A separate chronological stress test achieved ROC-AUC **0.5627**, substantially lower than the random-split result. The analysis does **not** establish future subscriptions, incremental revenue, causal uplift, or cost savings. Further work would include forward-time validation, stronger tabular baselines, verified feature timestamps, and a prospective evaluation subject to privacy and consent safeguards.

**Skills:** Python, PyTorch, scikit-learn, neural networks, feature engineering, model evaluation, financial-services analytics.

**Data source:** [UCI Bank Marketing](https://archive.ics.uci.edu/dataset/222/bank+marketing). This summary does not redistribute course materials or personal data.
