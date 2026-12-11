
# SENTINEL — SYSTEM REQUIREMENTS

## Functional Requirements

FR-01: The system shall ingest authorised cybersecurity activity logs.

FR-02: The system shall validate and preprocess incoming records.

FR-03: The system shall extract behavioural features.

FR-04: The system shall calculate anomaly scores using trained models.

FR-05: The system shall generate security alerts.

FR-06: The system shall explain relevant model outputs.

FR-07: Authorised users shall be able to review and investigate alerts.

FR-08: The system shall calculate cryptographic hashes for collected evidence files.

FR-09: The system shall support evidence verification against recorded hashes.

FR-10: The system shall maintain auditable investigation records.

## Non-Functional Requirements

NFR-01: Reproducible model experiments.

NFR-02: Secure configuration and credential management.

NFR-03: Role-based application access.

NFR-04: Data privacy and minimisation.

NFR-05: Traceable system activity.

NFR-06: Maintainable and modular architecture.

NFR-07: Documented model limitations.

## Initial Development Constraints

- Use public or controlled synthetic datasets.
- Do not ingest real patient records.
- Do not deploy autonomous disciplinary decisions.
- Require human review of security alerts.