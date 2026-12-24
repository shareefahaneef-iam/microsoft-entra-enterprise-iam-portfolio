# IAM Metrics, KPIs & Reporting

## Purpose
This module provides a management reporting model for enterprise Identity and Access Management (IAM), separating operational performance indicators (KPIs) from identity risk indicators (KRIs).

**Status:** Portfolio prototype using illustrative sample data. It is not connected to a live Microsoft Entra ID or SailPoint environment.

## Dashboard

The companion Excel workbook contains an interactive management dashboard, metric data, definitions and an action tracker.

[Open the Enterprise IAM Management Dashboard](../12-IAM-Metrics-and-Reporting/Enterprise_IAM_Management_Dashboard.xlsx)

The workbook uses illustrative sample data only. It is not a live connection to Microsoft Entra ID or SailPoint. Download the workbook from GitHub and open it in Excel to use its filters and dashboard features.

## Dashboard scope

### KPIs — operational performance
- Access review completion
- Leaver access revoked within SLA
- MFA coverage
- Provisioning within SLA

### KRIs — identity risk exposure
- Orphaned accounts
- Standing privileged assignments
- Dormant accounts over 90 days
- Open high-risk access exceptions

## Metric interpretation
- **Measurement Unit** identifies what is measured: percentage, accounts, assignments or exceptions.
- **Performance Direction** identifies whether a higher or lower result is better.
  - Higher: a larger value indicates better performance (for example, MFA coverage).
  - Lower: a smaller value indicates lower risk (for example, orphaned accounts).

## Management use
The dashboard should support:
- Monthly and quarterly reporting.
- Business-unit and application-level filtering.
- Target and threshold monitoring.
- Risk remediation ownership and due-date tracking.
- Management escalation of overdue or high-risk items.

## Governance requirements
Before production use, each metric must have:
1. An approved definition and calculation.
2. A documented data source and denominator.
3. An accountable metric owner.
4. An agreed target or risk threshold.
5. A reporting frequency.
6. Defined escalation and remediation actions.

Targets in the sample dataset are illustrative and must be calibrated to organisational risk appetite and control requirements.

## Supporting files
- [Metric-Definitions.csv](./Metric-Definitions.csv) — definitions, direction, target and suggested owner.
- [Sample-Metric-Data.csv](./Sample-Metric-Data.csv) — illustrative reporting data.
