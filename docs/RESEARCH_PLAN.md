
# SENTINEL — RESEARCH PLAN

## Research Theme

Explainable machine learning for user behavioural anomaly detection and digital evidence intelligence.

## 1. Research Areas

### A. User Behaviour Analytics

Investigate how user authentication, access patterns, working hours, and activity frequency can establish behavioural baselines.

### B. Insider Threat Detection

Investigate unusual activity associated with potentially compromised accounts, inappropriate access, and other insider-threat indicators.

### C. Machine Learning

Compare statistical baselines, unsupervised anomaly detection, and supervised classification.

### D. Explainability

Investigate how model explanations can help security personnel understand why an event received an anomaly score or classification.

### E. Digital Evidence Integrity

Investigate cryptographic hashing, timestamped records, auditability, and chain-of-custody processes.

## 2. Initial Dataset Investigation

Primary candidate:

CERT Insider Threat Dataset.

Assessment criteria:

- Dataset origin and documentation.
- Licensing and permitted research use.
- Available event types.
- User activity representation.
- Available labels.
- Missing values and data quality.
- Class imbalance.
- Temporal coverage.
- Suitability for behavioural analysis.

Secondary candidates:

- LANL authentication dataset.
- CIC-IDS2017.

## 3. Proposed Experiments

### Experiment 1 — Statistical Baseline

Develop rule-based and statistical anomaly indicators.

### Experiment 2 — Isolation Forest

Evaluate unsupervised anomaly detection.

### Experiment 3 — Local Outlier Factor

Investigate local density-based anomaly detection.

### Experiment 4 — Random Forest

Evaluate supervised classification where suitable labels exist.

### Experiment 5 — Gradient Boosting

Compare supervised model performance.

### Experiment 6 — Hybrid Detection

Investigate combining model scores with contextual security rules.

## 4. Evaluation Metrics

- Precision.
- Recall.
- F1-score.
- Precision-Recall AUC.
- False-positive rate.
- Confusion matrix.
- Inference time.

Use temporal or user-group-based validation where appropriate to avoid leakage.

## 5. Research Limitations

Public enterprise datasets do not automatically represent Kenyan healthcare environments.

Synthetic data and public datasets will be treated as experimental evidence, not proof of real-world effectiveness.

Healthcare-specific validation will require appropriately authorised data and privacy safeguards.

## 6. Expected Research Outcome

A reproducible comparison of behavioural anomaly detection approaches and an application demonstrating how detection results can support human-led security investigations.