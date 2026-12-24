# Module 09 — IAM Governance, Risk & Assurance

**Classification:** Architecture and Governance Design  
**Status:** Published portfolio design  
**Scenario:** Hypothetical UAE financial services organisation

## 1. Executive Summary

Identity and Access Management (IAM) is a critical enterprise security control. Weak identity governance can result in unauthorised access, excessive privileges, segregation-of-duties conflicts, data exposure, regulatory findings and operational disruption.

This module presents a proposed IAM Governance, Risk and Assurance Framework for a hypothetical financial services organisation. It establishes how IAM policies are structured, risks are assessed, controls are assigned, compliance is monitored, exceptions are approved and assurance findings are remediated.

The framework covers employees, contractors, third parties, privileged users, application identities and other non-human identities. It is designed to connect policy requirements with operational IAM processes and management oversight.

## 2. Business Objectives

- Establish clear accountability for IAM governance and control ownership.
- Define mandatory access control and identity management requirements.
- Align IAM risks with the enterprise information security risk framework.
- Establish consistent control design, operation and testing requirements.
- Improve the management of audit findings and control weaknesses.
- Ensure IAM exceptions are formally assessed, approved, time-bound and monitored.
- Provide management with measurable indicators of IAM control effectiveness.

## 3. Scope

The proposed framework covers:

- Identity lifecycle management: Joiner, Mover and Leaver.
- User access provisioning, modification and revocation.
- Role-based access control and entitlement governance.
- Segregation of Duties (SoD).
- Privileged and administrative access.
- Authentication and Multi-Factor Authentication (MFA).
- Periodic and event-driven access reviews.
- Application access and federation governance.
- Service principals, managed identities and other workload identities.
- IAM risk assessment, compliance monitoring and assurance.
- Audit findings, control exceptions and remediation.

## 4. Governance Operating Model

| Governance level | Main responsibilities |
|---|---|
| Board / Board Risk Committee | Oversight of significant technology and information security risks. |
| Executive management | Approval of security policies and material risk decisions within delegated authority. |
| Information Security | Security governance, control oversight, risk assessment and independent challenge. |
| IAM governance | IAM framework, standards, control monitoring, reporting and coordination. |
| Application and business owners | Access approval, entitlement ownership and periodic certification. |
| HR / People function | Authoritative employment and organisational change events. |
| IT / IAM operations | Access provisioning, modification, revocation and operational control execution. |
| Internal Audit | Independent assurance within its approved audit mandate. |

The organisation's formal delegation of authority determines who can approve policies, accept risks and authorise exceptions. Control ownership and control operation should be separated where practicable.

## 5. Information Security Policy and Standards Library

The policy library establishes minimum requirements for relevant business and technology functions.

| Document | Purpose |
|---|---|
| [Information Security Policy](./01-Information-Security-Policy/Information-Security-Policy.md) | Overarching information security principles and accountability. |
| [Access Control Policy](./02-Access-Control-Policy/Access-Control-Policy.md) | Requirements for granting, changing, reviewing and revoking access. |
| [Identity and Access Management Policy](./03-IAM-Policy/Identity-and-Access-Management-Policy.md) | Governance for identities and their lifecycle. |
| [Privileged Access Management Policy](./04-Privileged-Access-Policy/Privileged-Access-Management-Policy.md) | Additional requirements for administrative and high-risk access. |
| [Authentication and Credential Management Policy](./05-Authentication-Policy/Authentication-and-Credential-Management-Policy.md) | Authentication strength, MFA and credential protection. |
| [Access Review and Recertification Standard](./06-Access-Review-Standard/Access-Review-and-Recertification-Standard.md) | Minimum review scope, frequency, ownership and closure requirements. |

Policies establish mandatory principles and responsibilities. Standards define measurable minimum requirements. Procedures describe the operational steps used to implement them. The documents in this library are proposed examples and require organisational review and formal approval before adoption.

## 6. IAM Risk Management Framework

IAM risks should be identified, assessed, assigned to accountable owners and monitored through the enterprise risk management process.

**Risk score = Likelihood × Impact**

Likelihood and impact are assessed on a scale of 1 to 5.

| Score | Rating |
|---:|---|
| 1–4 | Low |
| 5–9 | Medium |
| 10–16 | High |
| 17–25 | Critical |

Inherent risk is assessed before considering controls. Residual risk reflects the risk remaining after relevant controls are considered. Risk owners determine treatment actions, target dates and escalation requirements.

### Illustrative IAM risk scenarios

- Terminated users retain active application access.
- Employees retain obsolete access following a role transfer.
- Excessive permanent privileged assignments increase the impact of account compromise.
- Segregation-of-duties conflicts remain unresolved.
- Privileged identities do not meet the required phishing-resistant MFA baseline.
- Application identities retain excessive permissions.
- Workload identities have unclear ownership or unmanaged credentials.
- Access certifications are incomplete or overdue.

## 7. IAM Control Framework

| Control ID | Control objective |
|---|---|
| IAM-C01 | All user identities must be uniquely identifiable and appropriately authorised. |
| IAM-C02 | Access must be based on business need, least privilege and approved roles. |
| IAM-C03 | Joiner, Mover and Leaver events must trigger appropriate access actions. |
| IAM-C04 | Privileged access must be restricted, approved, monitored and periodically reviewed. |
| IAM-C05 | Strong authentication and MFA must protect access in accordance with risk. |
| IAM-C06 | Access reviews must validate continued business need and entitlement appropriateness. |
| IAM-C07 | SoD conflicts must be identified, assessed and appropriately mitigated. |
| IAM-C08 | Application access and permissions must have accountable business and technical owners. |
| IAM-C09 | Workload identities and credentials must be inventoried and governed. |
| IAM-C10 | Access exceptions must be risk-assessed, approved and time-bound. |
| IAM-C11 | IAM activities and security-relevant events must be logged and monitored. |
| IAM-C12 | IAM control failures and audit findings must be tracked through remediation and closure. |

The detailed control matrix is maintained in [IAM-Control-Matrix.csv](./07-Governance-Registers/IAM-Control-Matrix.csv).

## 8. Control Testing and Assurance

Control testing assesses both:

- **Design effectiveness:** whether the control is appropriately designed to address the identified risk.
- **Operating effectiveness:** whether the control is consistently performed and produces the expected outcome.

Illustrative assurance activities include:

1. Sample leaver records and compare termination events with account revocation records.
2. Validate privileged access approvals, assignment duration and authentication requirements.
3. Examine access review completion, reviewer decisions and remediation closure.
4. Identify unresolved SoD conflicts and verify documented treatment.
5. Review workload identity ownership, permissions and credential governance.
6. Inspect exception approvals, compensating controls and expiry dates.

Testing frequency and sample size should be determined by risk, control criticality, transaction volume, prior findings and the organisation's assurance methodology. Test results should record scope, sample, criteria, exceptions, conclusion and remediation reference.

## 9. Audit Findings and Remediation

Findings should be risk-rated, assigned to accountable action owners and tracked to closure. Each record should identify the control weakness, root cause, business impact, management action, target date and validation requirement.

High and critical findings should be escalated through established governance channels. Closure should be supported by evidence and, where required, independent validation. The [IAM Audit and Remediation Tracker](./07-Governance-Registers/IAM-Audit-Remediation-Tracker.csv) provides a proposed tracking structure.

## 10. IAM Exception and Risk Acceptance Management

Exceptions must not become permanent alternatives to policy compliance. Each exception should include:

- The policy or control requirement being varied.
- A clear business justification and affected system or identity.
- A documented risk assessment.
- Compensating controls and monitoring arrangements.
- Business owner and authorised risk acceptance approval.
- Defined expiry date and remediation plan.
- Periodic reassessment and closure confirmation.

Risk acceptance must follow the organisation's delegated authority framework. The [IAM Exception Register](./07-Governance-Registers/IAM-Exception-Register.csv) provides a proposed record structure.

## 11. Management KPIs and KRIs

Suggested management indicators include:

- Percentage of access reviews completed within the required period.
- Percentage of leaver accounts revoked within the defined SLA.
- Number of active accounts associated with terminated users.
- Percentage of privileged identities protected by required phishing-resistant MFA.
- Number of overdue high-risk IAM findings.
- Number of expired or overdue access exceptions.
- Number of unresolved high-risk SoD conflicts.
- Percentage of workload identities with assigned business and technical owners.

Metric definitions, targets and escalation thresholds should be approved by the organisation and aligned with its risk appetite.

## 12. Roles and Responsibilities

- **Executive management:** approves policies and material risk decisions within delegated authority.
- **Information Security:** owns the security governance framework, provides oversight and challenges control weaknesses.
- **IAM governance:** maintains IAM policies and standards, coordinates control monitoring and reports risk.
- **Business and application owners:** approve access, own entitlements and complete access certifications.
- **HR / People function:** supplies authoritative employment and organisational change information.
- **IT / IAM operations:** executes authorised identity and access changes and maintains operational records.
- **Risk management:** supports risk assessment, escalation and risk acceptance governance.
- **Internal Audit:** provides independent assurance within its approved mandate.

## 13. Regulatory and Framework Alignment

The framework is intended to be mapped to requirements applicable to the organisation, not presented as a certification or guarantee of regulatory compliance. Relevant reference points include:

- UAE Central Bank requirements applicable to licensed financial institutions.
- UAE Information Assurance Regulation, where applicable.
- UAE Personal Data Protection Law, where personal data processing is in scope.
- ISO/IEC 27001 and ISO/IEC 27002.
- NIST Cybersecurity Framework and relevant NIST SP 800-53 controls.
- COBIT governance and management objectives.

The final documents must be validated against the organisation's regulatory permissions, applicable rulebooks, contractual obligations and internal policy hierarchy before formal adoption.

## 14. Relationship to Other Portfolio Modules

| Module | Relationship |
|---|---|
| 02 – Identity Lifecycle Management | Implements identity lifecycle requirements in the IAM Policy. |
| 03 – RBAC, Entitlement Management & SoD | Supports access control requirements and the IAM control framework. |
| 04 – Identity Governance & Access Reviews | Supports the Access Review and Recertification Standard. |
| 05 – Privileged Access Management | Provides detailed governance design for privileged access requirements. |
| 06 – Conditional Access & MFA | Supports the Authentication Policy and privileged MFA baseline. |
| 07 – Application Integration & Federation | Supports application access, federation and permission governance. |
| 08 – PowerShell & Identity Automation | Supports controlled monitoring and automation of IAM activities. |
| 10 – IAM Metrics, KPIs & Reporting | Provides management reporting for the governance framework. |
| 11 – Advanced Identity & Workload Governance | Supports non-human identity governance and risk management. |

## 15. Strategic Value and Leadership Perspective

A mature IAM governance framework moves IAM from an operational access administration function to a measurable enterprise security control discipline. It provides management with visibility into access-related risk, establishes accountability across business and technology functions, strengthens audit readiness and supports consistent implementation of security requirements.

## Supporting Governance Artefacts

- [IAM Risk Register](./07-Governance-Registers/IAM-Risk-Register.csv)
- [IAM Control Matrix](./07-Governance-Registers/IAM-Control-Matrix.csv)
- [IAM Audit and Remediation Tracker](./07-Governance-Registers/IAM-Audit-Remediation-Tracker.csv)
- [IAM Exception Register](./07-Governance-Registers/IAM-Exception-Register.csv)

All scenarios, examples, registers and policy documents in this module are hypothetical portfolio design artefacts. They do not represent approved policies or actual production control implementations.
