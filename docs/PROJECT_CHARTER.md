
# SENTINEL — PROJECT CHARTER

**Document version:** 1.0  
**Project status:** Approved concept; research validation pending  
**Project category:** Applied Machine Learning and Cybersecurity

## 1. Project Overview

Sentinel is a machine-learning-powered cybersecurity and digital evidence intelligence project.

The project investigates the use of behavioural analytics and machine learning to identify unusual digital activity, prioritise potential security incidents, explain detection outcomes, and support the preservation of digital evidence.

The initial application environment is small and medium-sized healthcare organisations in Kenya.

## 2. Problem Statement

Organisations increasingly depend on digital systems to manage sensitive information and operational activities.

Compromised accounts, inappropriate access, insider threats, and unusual system activity can create significant security risks.

Traditional security controls can identify known threats and policy violations, but detecting previously unseen behavioural patterns and providing useful investigative context remain challenging.

Sentinel will investigate whether machine learning can improve the identification and interpretation of suspicious digital behaviour while supporting accountable evidence management.

## 3. Main Aim

To design, develop, and evaluate an explainable machine-learning system for behavioural cybersecurity anomaly detection and digital evidence intelligence.

## 4. Specific Objectives

1. Investigate existing cybersecurity detection approaches and their limitations.
2. Identify and assess suitable public cybersecurity datasets.
3. Perform exploratory data analysis and feature engineering.
4. Develop baseline statistical and machine-learning detection models.
5. Compare supervised and unsupervised learning approaches.
6. Evaluate detection quality and false-positive behaviour.
7. Develop interpretable security alerts.
8. Design a digital evidence integrity and audit-trail component.
9. Develop an application for incident monitoring and investigation support.
10. Evaluate the technical feasibility and limitations of the resulting system.

## 5. Initial Scope

The initial version will focus on:

- User authentication behaviour.
- User activity patterns.
- Unusual access behaviour.
- Insider-threat indicators.
- Anomaly scoring.
- Security alert prioritisation.
- Model explanation.
- Evidence integrity verification.
- Investigation records and audit trails.

## 6. Out of Scope for the Initial Version

- Autonomous accusations or criminal determinations.
- Automatic employee disciplinary decisions.
- Unauthorised system monitoring.
- Offensive intrusion or exploitation functionality.
- Automated access to real patient records.
- Claims of courtroom admissibility without appropriate legal validation.
- Full enterprise security information and event management functionality.

## 7. Proposed Users

- Healthcare IT administrators.
- Authorised cybersecurity personnel.
- Internal security investigators.
- Digital forensic practitioners.
- Organisational compliance and audit personnel.

## 8. Research Questions

1. Can unsupervised learning identify unusual user behaviour without complete labelled attack data?
2. Which behavioural features contribute most to anomaly detection?
3. How do statistical baselines compare with machine-learning approaches?
4. Can combining machine-learning outputs with security rules improve alert quality?
5. How can explainability improve the usefulness of security alerts?
6. How can cryptographic integrity verification support digital evidence management?
7. What limitations arise when applying public enterprise cybersecurity datasets to healthcare environments?

## 9. Proposed Methodology

The project will follow an experimental applied machine-learning methodology:

1. Literature and competitor research.
2. Dataset identification and assessment.
3. Exploratory data analysis.
4. Data cleaning and feature engineering.
5. Baseline model development.
6. Machine-learning experimentation.
7. Model evaluation and comparison.
8. Application architecture and implementation.
9. Integration and testing.
10. Documentation and deployment.

## 10. Success Criteria

The project will be considered technically successful when:

- Data processing is reproducible.
- At least one baseline and multiple ML approaches have been evaluated.
- Model evaluation uses appropriate metrics.
- False positives and model limitations are documented.
- Predictions can be explained using relevant model features.
- Evidence integrity can be independently verified.
- The application can demonstrate the complete detection-to-investigation workflow.
- Installation and experiment reproduction instructions are documented.

## 11. Ethical and Legal Considerations

The project will use authorised data and controlled testing environments.

Real patient information will not be used in initial experiments.

Security alerts will be treated as investigative indicators, not proof of misconduct.

Privacy, data minimisation, access control, accountability, and applicable Kenyan data protection requirements will guide future deployment.

## 12. Expected Deliverables

- Research and competitor analysis.
- Dataset assessment.
- Cleaned and documented experimental data pipeline.
- Reproducible machine-learning experiments.
- Evaluated detection model.
- Explainable detection functionality.
- Evidence integrity component.
- Working application.
- Technical documentation.
- Final evaluation and deployment report.