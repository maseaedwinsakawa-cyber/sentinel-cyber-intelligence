
# SENTINEL — PRODUCT OPPORTUNITY ASSESSMENT

**Version:** 1.0
**Status:** Preliminary hypothesis

## 1. Proposed Opportunity

Develop a lightweight and explainable machine-learning platform that identifies suspicious digital behaviour and supports verifiable evidence management.

## 2. Initial Target Environment

Small and medium-sized healthcare organisations in Kenya.

Potential future environments:

- Pharmacies.
- Medical laboratories.
- Medical distributors.
- Small and medium-sized businesses.
- Public institutions.

## 3. Identified Product Opportunities

### Opportunity A: Behavioural Intelligence

Develop user behavioural baselines and identify unusual authentication and access activity.

### Opportunity B: Explainable Security Alerts

Provide understandable explanations of why a particular event received an anomaly score.

### Opportunity C: Digital Evidence Integrity

Support cryptographic hashing, integrity verification, evidence metadata and auditable custody records.

## 4. Proposed Differentiation

Sentinel will investigate the combination of:

1. Behavioural anomaly detection.
2. Explainable model outputs.
3. Contextual security risk assessment.
4. Cryptographic evidence verification.
5. Human-led investigation workflows.
6. Adaptable ingestion of authorised activity logs.

## 5. Initial Product Boundaries

The MVP will not attempt to:

- Replace enterprise SIEM platforms.
- Determine criminal guilt.
- Make autonomous disciplinary decisions.
- Perform unauthorised monitoring.
- Guarantee that all attacks will be detected.
- Claim legal admissibility of evidence automatically.

## 6. Proposed MVP

### Module 1: Data Ingestion

Import structured, authorised activity logs.

### Module 2: Data Processing

Validate, clean and transform events.

### Module 3: Behavioural Detection

Calculate anomaly scores using trained models.

### Module 4: Explainability

Present relevant features contributing to anomaly detection.

### Module 5: Incident Management

Allow authorised personnel to review and document alerts.

### Module 6: Evidence Integrity

Calculate SHA-256 hashes and verify evidence files against recorded hashes.

### Module 7: Reporting

Generate structured investigation reports.

## 7. Validation Questions

- Can the detection model identify known suspicious scenarios?
- How many false alerts does it produce?
- Can its explanations be understood by a human investigator?
- Can evidence integrity be independently verified?
- Can the application operate without a large enterprise security platform?
- Can the architecture accommodate different organisational log formats?

## 8. Risks

- Synthetic dataset limitations.
- High false-positive rates.
- Poor generalisation.
- Limited local validation data.
- Privacy and employment-monitoring concerns.
- Existing competitors already provide overlapping capabilities.

## 9. Preliminary Product Decision

Proceed with a focused research prototype.

Do not make commercial performance claims until independent validation is completed.

## 10. Future Expansion

Potential future extensions include:

- Network intrusion detection.
- Pharmaceutical supply-chain anomaly detection.
- Business transaction anomaly detection.
- Healthcare procurement risk analysis.
- Cross-system incident correlation.