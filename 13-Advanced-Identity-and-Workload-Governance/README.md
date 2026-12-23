# Advanced Identity & Workload Governance

## 1. Executive Summary

Enterprise identity governance extends beyond employees and contractors to include non-human identities such as application registrations, service principals, managed identities and automated workloads.

These identities may hold permissions to access business applications, cloud resources, APIs and sensitive information. Without appropriate governance, they can introduce excessive privileges, unmanaged credentials and unauthorised access.

This module presents an enterprise governance framework for Microsoft Entra workload identities, focusing on accountability, least privilege, credential security, lifecycle management, monitoring and auditability.

## 2. Business Objectives

The framework is designed to:

- Establish ownership and accountability for every workload identity.
- Maintain visibility of application registrations and service principals.
- Reduce excessive permissions and standing access.
- Govern application secrets, certificates and credential expiry.
- Identify inactive, orphaned or unowned identities.
- Strengthen oversight of privileged application permissions.
- Improve audit evidence and management reporting.

## 3. Scope

| Identity type | Description | Governance concern |
|---|---|---|
| Application registration | Application identity definition in Microsoft Entra ID | Application ownership, permissions and credentials |
| Service principal | Application identity within a tenant | Assigned access and tenant-level permissions |
| Managed identity | Azure-managed identity for supported workloads | Resource access and permission scope |
| Workload identity | Non-human identity used by applications or automated processes | Authentication, authorisation and lifecycle |

## 4. Governance Framework

### 4.1 Ownership and accountability

Every workload identity should have:

- A named business owner and technical/application owner.
- A documented business purpose and associated service.
- An approved environment and classification.
- A defined review and recertification frequency.
- A lifecycle status and retirement decision.

Identities without validated ownership should be treated as governance exceptions and investigated.

### 4.2 Least-privilege access

Permissions should be restricted to the minimum required for the workload's approved purpose.

Key controls include:

- Review Microsoft Graph application permissions and delegated permissions where applicable.
- Identify high-impact or privileged permissions.
- Require documented approval for sensitive permissions.
- Remove permissions that are no longer required.
- Avoid broad permissions where narrower alternatives are available.

### 4.3 Credential and secret governance

Application credentials must be governed to reduce the risk of unauthorised use.

Key controls include:

- Maintain an inventory of secrets and certificates, including owners and expiry dates.
- Define approved credential validity periods.
- Establish renewal and rotation procedures.
- Restrict access to credential-management functions.
- Investigate expired, unused or unmanaged credentials.
- Prefer managed identities or certificate-based authentication where appropriate and supported.

Secrets must not be stored in source code, shared documents or unsecured repositories.

### 4.4 Lifecycle management

Workload identities should follow a controlled lifecycle:

1. Request and business justification.
2. Risk assessment and approval.
3. Creation and ownership assignment.
4. Permission assignment and validation.
5. Periodic access and ownership review.
6. Credential renewal and maintenance.
7. Retirement and access revocation.

Decommissioned applications should not leave active service principals, credentials or permissions without a valid business requirement.

## 5. Risk Assessment

| Risk | Potential impact | Governance control |
|---|---|---|
| Unowned application identity | Unaccountable access | Mandatory ownership and exception escalation |
| Excessive application permissions | Unauthorised data or resource access | Permission review and least privilege |
| Long-lived credentials | Increased exposure if compromised | Credential expiry and rotation governance |
| Unused service principals | Unnecessary attack surface | Activity review and retirement process |
| Privileged application permissions | High-impact access misuse | Enhanced approval and periodic recertification |
| Incomplete identity inventory | Governance and audit gaps | Centralised inventory and reconciliation |

## 6. Governance Workflow

**Request → Assess → Approve → Provision → Monitor → Review → Retire**

Each stage should produce appropriate evidence:

- Request: business justification and application details.
- Assess: permission and risk assessment.
- Approve: recorded business and security approvals.
- Provision: identity, ownership and permission records.
- Monitor: credential and activity monitoring.
- Review: periodic owner certification and remediation.
- Retire: documented decommissioning and access removal.

## 7. Management KPIs and KRIs

### Key Performance Indicators (KPIs)

| Metric | Measurement |
|---|---|
| Workload identity ownership coverage | Percentage with validated owners |
| Workload identity review completion | Percentage reviewed within the defined cycle |
| Credential rotation compliance | Percentage rotated within policy |
| Application permission review completion | Percentage of in-scope applications reviewed |

### Key Risk Indicators (KRIs)

| Metric | Risk signal |
|---|---|
| Unowned workload identities | Identities without validated owners |
| High-risk permissions without approval | Sensitive permissions lacking recorded approval |
| Expired credentials | Credentials beyond their expiry date |
| Dormant workload identities | Identities with no justified recent activity |
| Overdue access reviews | Reviews not completed within the approved period |

Targets and thresholds should be defined according to organisational risk appetite and policy.

## 8. Governance and Accountability

| Stakeholder | Responsibility |
|---|---|
| Business owner | Confirms business purpose and continued requirement |
| Application owner | Maintains application details and technical accountability |
| IAM team | Maintains identity governance standards and review processes |
| Information Security | Defines security controls and assesses high-risk permissions |
| Cloud / Platform team | Implements and maintains technical configurations |
| Internal Audit / Compliance | Independently assesses control effectiveness |

## 9. Testing and Validation Scenarios

The framework can be assessed through scenarios such as:

1. Identifying a service principal without a recorded owner.
2. Identifying an application with excessive permissions.
3. Identifying an application credential approaching expiry.
4. Identifying an inactive workload identity.
5. Confirming that a privileged permission has documented approval.
6. Verifying that a retired application no longer retains unnecessary access.

Expected outcomes include ownership remediation, permission reduction, credential renewal, risk escalation or controlled retirement, as applicable.

## 10. Governance Artefacts

This module includes two working templates with completed example records:

- [Workload Identity Inventory](./Workload-Identity-Inventory-Template.csv) — records identity details, ownership, permissions, credentials, lifecycle status and review information. The examples show an active service principal, a managed identity and a legacy identity requiring an ownership and retirement decision.
- [Workload Identity Risk Assessment](./Workload-Identity-Risk-Assessment-Template.csv) — records risk scenarios, likelihood, impact, control effectiveness, residual risk and remediation actions. The examples show how excessive permissions, expired credentials and access scope are assessed and prioritised.

The example identities, identifiers and approval references are fictional. They demonstrate the governance process and are not tenant records.

### Risk scoring method

Likelihood and impact are each scored from 1 (lowest) to 5 (highest). The risk score is calculated as:

**Risk score = Likelihood × Impact**

| Score | Rating |
|---:|---|
| 1–4 | Low |
| 5–9 | Medium |
| 10–16 | High |
| 17–25 | Critical |

Inherent risk represents exposure before considering the effectiveness of controls. Residual risk represents the remaining exposure after controls are considered. Remediation actions should have an accountable owner, target date and status.

## 11. Strategic Value and Leadership Perspective

Workload identity governance is an important extension of enterprise IAM. Organisations increasingly depend on applications, APIs, cloud services and automated processes to access business-critical information.

A mature governance approach ensures that these identities are not overlooked simply because they do not represent human users.

The framework establishes accountability, strengthens least-privilege controls, reduces unmanaged access and provides management with measurable oversight of non-human identity risk.

**Key leadership message:** Every identity that can access organisational resources — whether human or non-human — must have a valid purpose, an accountable owner, approved permissions and a controlled lifecycle.
