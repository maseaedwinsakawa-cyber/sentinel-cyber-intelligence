
# SENTINEL

### Explainable Machine Learning for Cybersecurity and Digital Evidence Intelligence

Sentinel is an applied machine learning project investigating how behavioural analytics and anomaly detection can help organisations identify suspicious digital activity, understand potential security incidents, and maintain verifiable digital evidence.

## Project Vision

To develop an intelligent cybersecurity platform that detects unusual user behaviour, provides understandable security alerts, and supports human-led digital investigations.

## Initial Research Environment

Small and medium-sized healthcare organisations in Kenya.

The initial research will use public cybersecurity datasets and controlled simulated scenarios. It will not initially process real patient records or monitor real healthcare employees.

## Core Objectives

1. Investigate machine learning approaches to user behavioural anomaly detection.
2. Identify suspicious activity patterns in authorised digital activity logs.
3. Compare supervised and unsupervised detection techniques.
4. Develop interpretable security alerts.
5. Implement cryptographic integrity verification for digital evidence.
6. Build an application for security monitoring and investigation management.
7. Evaluate model performance, limitations, and practical deployment considerations.

## Initial Research Dataset

The CERT Insider Threat Dataset will be investigated as the primary candidate dataset.

Additional datasets may be used for independent evaluation and future extensions.

## Proposed Technology Stack

- Python
- Pandas and NumPy
- Scikit-learn
- SHAP
- FastAPI
- Streamlit
- PostgreSQL
- Pytest
- Git and GitHub

Technology choices will be confirmed during implementation.

## Project Structure

```text
sentinel-cyber-intelligence/
├── app/
├── data/
│   ├── raw/
│   ├── processed/
│   └── external/
├── docs/
├── experiments/
├── models/
├── notebooks/
├── reports/
├── src/
│   ├── api/
│   ├── data/
│   ├── evaluation/
│   ├── features/
│   └── models/
├── tests/
├── .gitignore
└── README.md
```

## Research Principles

- Reproducible experiments.
- Responsible use of datasets.
- Data privacy and minimisation.
- Explainable model outputs.
- Human review of security alerts.
- No assumption that an anomaly proves malicious intent.
- Evidence integrity and auditability.

## Current Status

**Phase:** Project foundation and research planning.

No machine learning model has been trained yet.

## Disclaimer

Sentinel is intended for authorised defensive cybersecurity research and investigation support. Machine learning outputs are indicators requiring human assessment, not legal findings or proof of wrongdoing.
