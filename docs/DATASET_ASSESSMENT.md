
# SENTINEL — DATASET ASSESSMENT

**Version:** 1.0
**Status:** Initial dataset screening

## 1. Research Objective

Identify datasets suitable for researching user behavioural anomaly detection and insider threat indicators.

## 2. CERT Insider Threat Test Dataset

Official source:
https://www.sei.cmu.edu/library/insider-threat-test-dataset/

DOI:
https://doi.org/10.1184/R1/12841247.v1

### Documented characteristics

- Synthetic employee background activity.
- Synthetic malicious actor activity.
- Multiple dataset releases.
- Dataset-specific documentation.
- Answer key describing malicious scenarios.

### Proposed research applications

- Employee behavioural profiling.
- Insider threat scenario detection.
- Anomaly detection.
- Supervised classification where suitable labels can be constructed.
- Explainable model evaluation.

### Limitations

- Synthetic rather than directly observed healthcare activity.
- Results may not generalise to actual healthcare institutions.
- Release-specific features and scenarios must be inspected.
- Data imbalance and scenario leakage require investigation.

### Initial decision

Selected as the primary dataset candidate for the first research experiments.

## 3. LANL Authentication Dataset

Official source:
https://csr.lanl.gov/data/auth/

### Documented characteristics

- 708,304,516 successful authentication events.
- 11,362 anonymised users.
- 22,284 computers.
- Nine continuous months.
- Events represented as time, user and computer.

### Proposed research applications

- Authentication behavioural baselines.
- User-computer relationships.
- Unusual access patterns.
- Unsupervised anomaly detection.

### Limitations

- Very large dataset.
- Basic authentication dataset contains no malicious-activity labels.
- Some central authentication events are excluded.
- Cannot independently establish attack-detection effectiveness.

### Initial decision

Retain as a secondary research dataset.

## 4. CIC-IDS2017

Official source:
https://www.unb.ca/cic/datasets/ids-2017.html

### Documented characteristics

- Labelled network traffic.
- Benign and malicious activity.
- Multiple attack categories.
- PCAP and derived flow features.
- Five-day capture period.

### Proposed research applications

- Network intrusion detection.
- Supervised classification.
- Future network anomaly detection extension.

### Limitations

- Different research problem from user behavioural analytics.
- Synthetic experimental environment.
- Limited capture period.
- Not a direct representation of healthcare user activity.

### Initial decision

Defer until a future Sentinel network-security extension.

## 5. Dataset Selection

| Dataset | Priority | Purpose |
|---|---|---|
| CERT | Primary | Insider threat research |
| LANL | Secondary | Authentication behaviour research |
| CIC-IDS2017 | Deferred | Network intrusion detection |

## 6. Data Governance

- Do not commit raw datasets to GitHub.
- Record dataset source and version.
- Review licensing and usage terms.
- Document preprocessing.
- Maintain reproducible experiments.
- Do not use real patient records in initial experiments.

## 7. Next Actions

1. Obtain and inspect CERT documentation.
2. Identify the most appropriate dataset release.
3. Inspect available files and fields.
4. Understand malicious scenario labels.
5. Evaluate class balance.
6. Define the first research dataset.
7. Document the selection decision.