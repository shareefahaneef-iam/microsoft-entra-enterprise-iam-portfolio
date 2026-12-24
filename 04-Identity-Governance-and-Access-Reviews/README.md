# Module 04 — Identity Governance & Access Reviews

**Classification:** Architecture and Governance Design  
**Scenario:** Hypothetical financial services organisation  
**Governance platforms:** Microsoft Entra ID Governance and SailPoint IdentityIQ

## 1. Executive Summary

An effective access governance programme verifies that access remains appropriate throughout the identity lifecycle. Periodic access certification provides scheduled oversight, while event-driven reviews address material changes in a user's employment or responsibilities.

This module defines a proposed operating model for user access reviews, reviewer accountability, mover-event reviews, remediation, escalation and management reporting. It combines periodic certification with targeted reviews triggered by department transfers, job-title changes and changes in business responsibilities.

## 2. Business Objectives

- Confirm that access remains aligned with current business responsibilities.
- Identify excessive, obsolete, conflicting and unauthorised access.
- Establish accountable business and application ownership for access decisions.
- Reduce access accumulation when users change roles or departments.
- Ensure revocation decisions are completed and verified within defined service levels.
- Improve auditability, regulatory assurance and management visibility.

## 3. Scope

The proposed programme covers:
- Employee, contractor and third-party user access.
- Application access, business roles and technical entitlements.
- Privileged and administrative permissions.
- Sensitive and high-risk access.
- Department, job-title, role and responsibility changes.
- Access exceptions and outstanding remediation.

Workload and service identities are addressed separately through the workload identity governance controls in Module 13.

## 4. Access Review Framework

| Review type | Purpose | Suggested frequency |
|---|---|---|
| User access review | Validate user access across in-scope applications | Quarterly |
| Privileged access review | Confirm elevated permissions remain necessary | Monthly |
| Application access review | Validate application-specific access and entitlements | Quarterly |
| Business role membership review | Confirm role assignments remain appropriate | Quarterly |
| High-risk entitlement review | Assess sensitive permissions and conflicts | Monthly |
| External user review | Validate contractor and third-party access | Monthly |
| Mover-event review | Reassess access after a material employment or responsibility change | Event-driven |

These frequencies are proposed baselines. The organisation should set final intervals according to risk, regulatory obligations, application criticality and internal policy.

## 5. Periodic Access Review Lifecycle

1. **Define scope:** Identify applications, identities, roles, entitlements and risk categories included in the campaign.
2. **Assign reviewers:** Select managers, application owners or entitlement owners with appropriate decision authority.
3. **Launch certification:** Provide reviewers with access details and relevant business context, including risk indicators and last-activity information where available.
4. **Review and decide:** Record whether access should be retained, revoked or escalated for investigation.
5. **Remediate:** Process approved revocations and corrections, track failures and escalate overdue actions.
6. **Close and report:** Confirm completion, retain decision records and report unresolved risks to governance stakeholders.

## 6. Event-Driven Access Reviews — Mover Process

### 6.1 Objective

Initiate a targeted access review when an employee changes department, job title, business role, reporting function or other organisational attribute that may affect access requirements.

The purpose is to reassess existing access against the user's new responsibilities rather than simply adding new permissions to the existing access set.

### 6.2 Triggering events

Potential triggers include:
- Department or business-unit transfer.
- Job-title or position change.
- Change in business role or functional responsibilities.
- Change in reporting line where access accountability is affected.
- Internal transfer between legal entities or operating locations where access requirements differ.

A change in job-title text alone should not automatically result in unnecessary access changes. The workflow should assess whether the change represents a material change in responsibilities or the approved role mapping.

### 6.3 Proposed process

1. **HR event recorded:** The authoritative HR system records the employee's approved organisational change, including effective date and relevant before-and-after attributes.
2. **Change detected:** An authorised HR-to-IAM integration or controlled workflow detects the event and validates the identity record.
3. **Mover review initiated:** The identity governance process creates a review of the user's current application access, business roles, entitlements and privileged permissions.
4. **Previous access assessed:** The former manager and relevant application or entitlement owners determine which existing permissions are no longer required.
5. **New access assessed:** The new manager and relevant owners validate access required for the new responsibilities against the approved role model and Access Control Matrix.
6. **Risk and SoD checks performed:** Proposed access changes are assessed for excessive permissions, incompatible duties and policy violations.
7. **Changes approved and implemented:** Obsolete access is revoked and new access is provisioned only after the required approvals. Exceptions follow the formal risk-acceptance process.
8. **Closure verified:** The IAM governance function tracks completion, confirms that revocations have been executed and escalates overdue or failed actions.

### 6.4 Mover review accountability

| Stakeholder | Responsibility |
|---|---|
| HR / authoritative source owner | Records and maintains approved organisational changes |
| Former manager | Confirms access no longer required for the previous role |
| New manager | Validates access needed for the new responsibilities |
| Application / entitlement owner | Confirms application-specific access and permission requirements |
| IAM governance | Defines the workflow, monitors review completion and oversees exceptions |
| IT / application operations | Executes approved access changes and confirms completion |
| Risk and compliance | Provides oversight for material risks and accepted exceptions |

### 6.5 Illustrative mover scenario

A hypothetical employee transfers from Accounts Payable to Financial Control.

| Attribute | Previous position | New position |
|---|---|---|
| Department | Accounts Payable | Financial Control |
| Job title | Payment Officer | Finance Analyst |
| Existing access | Payment initiation and vendor maintenance | Subject to reassessment |
| Potential new access | Not applicable | Financial reporting and journal review |
| Governance action | Former manager and owners assess existing permissions | New manager and owners validate required access; SoD checks are completed |

The outcome is not an automatic role-to-role permission replacement. Each access decision remains subject to ownership, business need, approval and SoD validation.

### 6.6 Mover control requirements

- Trigger reviews from authoritative and approved organisational-change events.
- Capture the previous and new organisational attributes and the effective date.
- Assess existing access before granting additional permissions.
- Involve both former and new management where their accountability is relevant.
- Apply role-model and SoD checks to proposed access changes.
- Prioritise sensitive and privileged access for timely assessment.
- Track revocation and provisioning actions to confirmed completion.
- Escalate failed integrations, incomplete reviews and overdue remediation.
- Retain a traceable record of the trigger, decisions, approvals, actions and closure.

## 7. Reviewer Decision Model

| Decision | Governance treatment |
|---|---|
| Approve / retain | Access remains valid for the user's responsibilities |
| Revoke | Access removal is required |
| Reassign | Route the decision to the appropriate authorised reviewer |
| Escalate | Obtain further investigation or formal risk assessment |
| No response | Escalate according to the review policy; do not treat silence as approval |

## 8. Sample Review Scenarios

| Scenario | Review finding | Proposed action |
|---|---|---|
| Employee transfers to another department | Previous department access remains assigned | Revoke obsolete access and validate new role requirements |
| Contractor engagement expires | Account remains active | Initiate access removal and investigate the lifecycle control failure |
| User has conflicting finance permissions | Potential SoD conflict identified | Remove one conflicting permission or assess a formally approved exception |
| Administrator retains permanent elevated access | Standing privilege identified | Assess eligibility for time-bound privileged access |
| Application owner does not respond | Review remains incomplete | Escalate and track to closure |

## 9. Management KPIs and KRIs

### Key Performance Indicators (KPIs)

- Access review completion rate.
- Percentage of reviews completed within the defined SLA.
- Percentage of revocation decisions completed within the remediation SLA.
- Percentage of reviews completed by authorised reviewers.
- Average time to close access review actions.
- Percentage of qualifying mover events that initiate a review within the defined SLA.
- Percentage of mover-related obsolete access removed within the defined SLA.

### Key Risk Indicators (KRIs)

- Overdue access reviews.
- Unresolved high-risk access decisions.
- Revocation actions pending beyond SLA.
- Reviews completed without appropriate ownership.
- Repeated reviewer non-response.
- Users retaining access from previous roles beyond the permitted transition period.
- Mover events not detected or not converted into access reviews.
- Unresolved access exceptions and SoD conflicts following transfers.

## 10. Control Validation and Audit

The proposed control framework should verify that:

- Periodic reviews are performed at the approved frequency.
- Mover reviews are initiated from authorised organisational-change events.
- Review scope reflects the user's previous and new responsibilities.
- Reviewers have appropriate authority and sufficient access context.
- Decisions are traceable to identifiable reviewers.
- Revocation decisions result in confirmed access removal.
- New access is approved and checked against role and SoD requirements.
- Exceptions have documented justification, ownership, approval and expiry.
- Overdue reviews, failed actions and integration exceptions are escalated.
- Review and remediation records are retained according to the organisation's retention policy.

## 11. Governance Technology Alignment

The following describes a proposed division of responsibilities; actual capabilities and integrations depend on licensing, configuration and the organisation's technology architecture.

| Governance capability | Microsoft Entra ID Governance | SailPoint IdentityIQ |
|---|---|---|
| Access certification | Supports access reviews for eligible identity and resource scenarios | Supports access certification campaigns |
| Reviewer decisions | Provides review decisions and outcomes within supported review workflows | Provides certification decisions and campaign tracking |
| Lifecycle event integration | Can use connected identity lifecycle and provisioning capabilities, subject to configuration | Can use identity attributes, lifecycle events and configured workflows |
| Access remediation | Can apply supported access changes through configured governance and provisioning processes | Can orchestrate or integrate access changes through configured connectors and workflows |
| Governance reporting | Provides review status and governance information within supported reporting capabilities | Provides certification and governance reporting based on configured data |

The platforms should be integrated with authoritative identity data and application ownership processes. Neither platform removes the need for clear business accountability, approved role definitions or effective remediation controls.

## 12. Strategic Value and Leadership Perspective

A mature access review programme moves IAM beyond periodic certification exercises towards continuous accountability for access risk. Combining scheduled reviews with event-driven mover reviews helps reduce excessive access, prevent permission accumulation and maintain alignment between access and business responsibilities.

Management reporting should assess not only review completion, but also the quality of decisions, timeliness of remediation, effectiveness of mover controls and recurring weaknesses. This provides business leadership, risk functions, internal audit and regulators with a clearer view of identity-related control effectiveness.

---

**Portfolio classification:** Architecture and Governance Design. The scenarios and workflows in this module are hypothetical proposed designs, not representations of a production implementation.
