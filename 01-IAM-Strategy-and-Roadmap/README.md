# Module 01 – Enterprise IAM Strategy & Roadmap

**Portfolio Area:** Enterprise Identity & Access Management  
**Primary Technologies:** Microsoft Entra ID and SailPoint IdentityIQ  
**Classification:** Architecture and Governance Design  
**Scenario:** Illustrative enterprise environment with banking-style security, governance and regulatory requirements.

## 1. Executive Summary

An effective Enterprise Identity and Access Management (IAM) strategy establishes a consistent approach to managing digital identities, controlling access to business applications, protecting privileged accounts and maintaining accountability throughout the identity lifecycle.

This case study proposes an enterprise IAM strategy that combines Microsoft Entra ID and SailPoint IdentityIQ to strengthen identity governance, authentication security, access control and management oversight.

The strategy focuses on:

- Establishing centralised identity governance and accountability.
- Improving Joiner, Mover and Leaver (JML) processes.
- Strengthening Role-Based Access Control (RBAC) and Segregation of Duties (SoD).
- Improving access certification and periodic access reviews.
- Reducing excessive, dormant and inappropriate access.
- Strengthening privileged access governance.
- Improving audit readiness, reporting and management visibility.

## 2. Business Objectives

The proposed IAM strategy aims to achieve the following business outcomes:

| Objective | Expected outcome |
|---|---|
| Identity lifecycle governance | Timely and controlled access provisioning and revocation |
| Access governance | Appropriate access based on business roles and responsibilities |
| Privileged access security | Reduced excessive and standing privileged access |
| Authentication security | Strong authentication and risk-based access controls |
| Regulatory assurance | Consistent control evidence and audit traceability |
| Operational efficiency | Reduced manual effort through automation |
| Management oversight | Meaningful IAM KPIs, KRIs and remediation reporting |

## 3. Scope of the IAM Strategy

The proposed strategy covers the following identity categories:

- Employees and permanent staff.
- Contractors and outsourced personnel.
- Third-party and vendor users.
- Privileged and administrative identities.
- Service accounts and non-human identities.
- Cloud, on-premises and SaaS application identities.

The scope includes identity lifecycle management, access governance, authentication, privileged access, application integration, monitoring and assurance.

## 4. Proposed Target Architecture

The proposed architecture assigns complementary responsibilities to SailPoint IdentityIQ and Microsoft Entra ID.

**SailPoint IdentityIQ – Identity Governance**

- Identity lifecycle governance and JML workflows.
- Access request and approval processes.
- Role management and access policy enforcement.
- Segregation of Duties controls.
- Periodic access certification.
- Governance reporting and audit evidence.

**Microsoft Entra ID – Identity Security and Access**

- Identity administration and directory services.
- Authentication and Single Sign-On (SSO).
- Multifactor Authentication (MFA).
- Conditional Access policies.
- Privileged Identity Management (PIM).
- Application registrations and enterprise application access.
- Hybrid identity capabilities where required.

The integration and division of responsibilities would be validated against the organisation's existing configuration, licensing and application landscape.

### Conceptual identity flow

1. Authoritative identity sources provide employee and contractor identity information.
2. SailPoint supports identity lifecycle governance, access requests, role management and access certification.
3. Microsoft Entra ID supports authentication, MFA, Conditional Access and privileged identity capabilities.
4. Applications and infrastructure consume identities and access entitlements through the appropriate integration mechanisms.
5. IAM reporting and assurance processes provide management visibility, control monitoring and audit evidence.

## 5. Key Governance and Security Controls

| Control area | Proposed control |
|---|---|
| Identity lifecycle | Documented JML workflows and defined provisioning/revocation SLAs |
| Access requests | Business justification, approval and ownership |
| RBAC | Role-based access aligned with job responsibilities |
| SoD | Identification, prevention and remediation of conflicting access |
| Access reviews | Risk-based periodic certification by designated owners |
| Privileged access | PIM, time-bound elevation and periodic privileged access reviews |
| Authentication | MFA and risk-based Conditional Access |
| Application governance | Application inventory, ownership and access accountability |
| Non-human identities | Defined ownership, credential protection and periodic review |
| Audit and assurance | Traceable approvals, review evidence and remediation records |

## 6. IAM Maturity Assessment Framework

A maturity assessment should establish the current state before defining implementation priorities.

The following five-level model is proposed:

| Level | Maturity | Description |
|---|---|---|
| 1 | Initial | Processes are largely manual and inconsistent |
| 2 | Developing | Basic controls exist but are not consistently applied |
| 3 | Defined | Standardised policies, ownership and processes are established |
| 4 | Managed | Controls are measured, monitored and increasingly automated |
| 5 | Optimised | Continuous improvement and risk-based governance are embedded |

Assessment dimensions:

- Identity lifecycle management.
- Access governance and certification.
- RBAC and SoD.
- Privileged access management.
- Authentication and access security.
- Application and third-party identity governance.
- Service account and workload identity governance.
- Monitoring, reporting and audit assurance.

**Assessment approach:** Review policies, process documentation, system configurations, access records, audit findings, stakeholder interviews and available performance metrics.

No maturity scores are assumed in this case study. Actual scores should only be assigned after evidence-based assessment.

## 7. Proposed 12-Month IAM Roadmap

| Period | Focus | Key activities |
|---|---|---|
| Months 1–3 | Foundation and assessment | Stakeholder engagement, identity and application inventory, policy review, ownership and baseline assessment |
| Months 4–6 | Access governance | JML improvements, RBAC assessment, SoD controls, access certification and remediation |
| Months 7–9 | Privileged identity security | PIM governance, privileged access reviews, standing privilege reduction and service account controls |
| Months 10–12 | Optimisation and assurance | Automation opportunities, management dashboards, control testing, application integration priorities and continuous improvement |

Implementation priorities should be validated against business risk, regulatory obligations, technical dependencies, resources and budget.

## 8. Management KPIs and KRIs

### Key Performance Indicators (KPIs)

| KPI | Measurement |
|---|---|
| Access review completion | Percentage of reviews completed within the defined period |
| Leaver access revocation | Percentage of leaver access removed within SLA |
| MFA coverage | Percentage of in-scope identities protected by MFA |
| Provisioning SLA compliance | Percentage of access requests completed within SLA |
| Application ownership coverage | Percentage of applications with assigned business and technical owners |

### Key Risk Indicators (KRIs)

| KRI | Risk being monitored |
|---|---|
| Orphaned accounts | Accounts without valid identity ownership |
| Dormant accounts | Inactive accounts retaining access |
| Standing privileged assignments | Excessive permanent administrative privileges |
| Overdue access reviews | Uncertified access and delayed risk decisions |
| Open high-risk access exceptions | Unresolved access policy violations or control exceptions |

Metrics should have clearly defined owners, reporting frequency, thresholds and remediation responsibilities.

## 9. Governance and Accountability

An effective IAM operating model requires clearly assigned responsibilities.

| Stakeholder | Responsibility |
|---|---|
| CISO / Information Security | Security direction, risk oversight and policy sponsorship |
| IAM Governance | IAM framework, controls, standards and assurance |
| IAM Operations | Identity administration and operational control execution |
| Application Owners | Application access approval and periodic certification |
| Business Managers | Validation of user access and business justification |
| HR | Authoritative employee lifecycle information |
| Internal Audit | Independent control assessment and assurance |
| IT / Platform Teams | Technical integration and platform support |

## 10. Key Risks and Mitigation

| Risk | Proposed mitigation |
|---|---|
| Inaccurate identity source data | Data validation and authoritative source ownership |
| Excessive access privileges | RBAC, least privilege and periodic reviews |
| Delayed leaver deprovisioning | Automated lifecycle triggers and SLA monitoring |
| Inconsistent application ownership | Formal ownership register and accountability |
| Privileged access exposure | PIM, time-bound access and monitoring |
| Incomplete audit evidence | Standardised evidence retention and control reporting |
| Integration complexity | Phased implementation and dependency assessment |

## 11. Expected Business Outcomes

Successful implementation of the strategy is expected to support:

- Improved visibility and accountability over enterprise identities.
- More consistent access governance across business applications.
- Reduced inappropriate and excessive access.
- Stronger privileged identity controls.
- Improved regulatory and audit readiness.
- More efficient identity lifecycle processes.
- Better management oversight through measurable IAM performance and risk indicators.

These are intended outcomes, not claimed results from an actual deployment.

## 12. Portfolio Evidence and Validation Plan

To demonstrate the practical application of this strategy, the following supporting evidence can be developed in subsequent portfolio modules:

1. Conceptual IAM architecture diagram.
2. Identity lifecycle workflow.
3. RBAC and SoD control matrix.
4. Access certification scenario and sample results.
5. Privileged access governance design.
6. Conditional Access and MFA configuration evidence from a genuine lab.
7. IAM KPI/KRI management dashboard.
8. Sample audit evidence and remediation tracker.

**Evidence classification:** Architecture and governance design. Any subsequent hands-on configuration, simulation or testing will be labelled separately.

## 13. Strategic Value and Leadership Perspective

This strategy demonstrates an approach to enterprise IAM that balances identity security, governance, operational efficiency and regulatory assurance.

The key principle is that IAM should not be treated solely as an access provisioning function. It should operate as an enterprise security and governance discipline, supported by clear ownership, enforceable controls, measurable performance and continuous risk monitoring.
