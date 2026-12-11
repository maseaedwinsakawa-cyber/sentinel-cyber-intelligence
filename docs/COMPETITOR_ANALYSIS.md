
# SENTINEL — COMPETITOR ANALYSIS

**Version:** 1.0
**Status:** Preliminary research
**Research focus:** Insider threat detection and behavioural cybersecurity

## 1. Purpose

Investigate existing commercial cybersecurity solutions that offer user behaviour analytics, insider risk detection, anomaly detection and investigation management.

The purpose is to identify existing capabilities and determine where Sentinel may offer a meaningful technical contribution.

## 2. Microsoft Purview Insider Risk Management

Official source:
https://learn.microsoft.com/en-us/purview/insider-risk-management-solution-overview

### Documented capabilities

- Correlation of user activity and risk indicators.
- Insider risk policies.
- Investigation and case management.
- Role-based access controls.
- User pseudonymisation.
- Audit logs.

### Implementation considerations

- Requires appropriate licensing.
- Requires configuration of permissions, audit logs and policies.
- Certain activity indicators depend on connected services.
- Closely integrated with Microsoft 365 and related Microsoft services.

### Sentinel research implication

Investigate a lightweight and adaptable approach to ingesting structured activity logs from different systems.

## 3. Splunk User Behavior Analytics

Official source:
https://splunkbase.splunk.com/app/2941

### Documented capabilities

- Unsupervised machine learning.
- User and device anomaly detection.
- Threat correlation.
- Risk scoring.
- Supporting evidence for security analysts.
- Integration with Splunk Enterprise Security.

### Implementation considerations

Further investigate deployment, integration and infrastructure requirements.

### Sentinel research implication

Anomaly detection alone is not a defensible differentiator.

## 4. Exabeam

Official source:
https://www.exabeam.com/capabilities/insider-threats/

### Documented capabilities

- User and entity behaviour analytics.
- Behavioural baselining.
- Risk scoring.
- Cross-event correlation.
- Investigation support.
- Human and non-human identity monitoring.

### Implementation considerations

Further investigate deployment costs, data-source requirements and suitability for resource-constrained organisations.

### Sentinel research implication

Explore explainable detection and evidence integrity as connected capabilities.

## 5. Preliminary Comparison

| Capability | Microsoft | Splunk UBA | Exabeam |
|---|---|---|---|
| Behaviour analytics | Yes | Yes | Yes |
| ML anomaly detection | Risk analytics | Yes | Yes |
| Investigation workflows | Yes | Yes | Yes |
| Risk prioritisation | Yes | Yes | Yes |
| Enterprise integrations | Yes | Yes | Yes |

## 6. Preliminary Research Gaps

These are hypotheses requiring further validation:

1. Accessibility of advanced security analytics to smaller organisations.
2. Integration across heterogeneous and non-Microsoft environments.
3. Transparent and understandable explanations for individual anomaly alerts.
4. Integration of ML alerts with independently verifiable evidence records.
5. Practical deployment in resource-constrained healthcare environments.

## 7. Competitive Positioning

Sentinel will not attempt to reproduce an entire enterprise SIEM.

Its initial focus will be:

- Behavioural anomaly detection.
- Explainable alerts.
- Evidence integrity verification.
- Human-led investigations.
- Lightweight application architecture.

## 8. Limitations of This Analysis

This is a preliminary competitor review, not an exhaustive market study.

Vendor documentation establishes advertised product capabilities but does not independently establish detection effectiveness or comparative performance.

Independent testing, product documentation and further market research are required before making comparative performance or market-gap claims.