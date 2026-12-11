
# SENTINEL — SYSTEM ARCHITECTURE

## Proposed Architecture

### 1. Data Layer
Responsible for authorised event-log ingestion and dataset management.

### 2. Processing Layer
Responsible for validation, cleaning, transformation and feature engineering.

### 3. Machine Learning Layer
Responsible for baseline detection, anomaly scoring, classification and model explanations.

### 4. Application API
Responsible for exposing detection functionality through controlled API endpoints.

### 5. Evidence Layer
Responsible for cryptographic hashing, evidence metadata, integrity verification and audit records.

### 6. Presentation Layer
Responsible for security dashboards, alerts, investigations and reporting.

## Proposed Technology

- Python
- Pandas
- NumPy
- Scikit-learn
- SHAP
- FastAPI
- Streamlit
- PostgreSQL
- Pytest

## Architecture Status

Proposed architecture. Subject to refinement following research and requirements validation.