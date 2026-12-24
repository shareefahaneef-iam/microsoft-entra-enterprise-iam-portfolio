# Module 02 – Identity Lifecycle Management (Joiner, Mover and Leaver)

**Portfolio Area:** Enterprise Identity & Access Management  
**Primary Technologies:** Microsoft Entra ID and SailPoint IdentityIQ  
**Classification:** Architecture and Governance Design  
**Scenario:** Illustrative enterprise environment with employee, contractor and third-party identities.

## 1. Executive Summary

Identity Lifecycle Management establishes how identities and their access rights are created, modified, reviewed and removed throughout the employment or engagement lifecycle.

An effective Joiner, Mover and Leaver (JML) framework ensures that individuals receive appropriate access when they join, have their access adjusted when their responsibilities change, and lose access promptly when their employment or engagement ends.

This case study proposes an enterprise JML governance framework using SailPoint IdentityIQ for identity governance and Microsoft Entra ID for identity administration and access security.

## 2. Business Objectives

- Establish consistent identity lifecycle processes.
- Ensure access is aligned with job responsibilities.
- Reduce excessive and inappropriate access.
- Improve timely provisioning and deprovisioning.
- Strengthen accountability through defined approvals and ownership.
- Improve audit readiness through traceable lifecycle records.
- Reduce manual intervention through appropriate workflow automation.

## 3. Scope

The proposed framework covers:

- Permanent employees.
- Temporary employees and contractors.
- Outsourced personnel.
- Third-party and vendor users.
- Employees transferring between departments or roles.
- Employees changing reporting lines or responsibilities.
- Terminated employees and expired contractor engagements.
- Associated application and privileged access.

## 4. Joiner Process

The Joiner process governs identity creation and initial access provisioning.

**Proposed workflow:**

1. HR or an authorised engagement function records the new joiner.
2. Identity information is validated against the authoritative source.
3. An identity record is established in the governance platform.
4. Access requirements are determined using job role, department and business responsibilities.
5. Required approvals are obtained from the relevant manager and application owner.
6. Approved access is provisioned through the appropriate identity and application processes.
7. Completion is recorded and made available for audit.

**Key controls:**

- Unique identity assignment.
- Validation of employment or engagement status.
- Role-based access allocation.
- Approval before access provisioning.
- Least-privilege access.
- Defined provisioning service levels.
- Traceable approval and provisioning records.

## 5. Mover Process

The Mover process ensures access remains appropriate when an individual changes role, department, location or responsibilities.

**Proposed workflow:**

1. A role or organisational change is received from the authoritative source.
2. Existing access is assessed against the individual's new responsibilities.
3. Access that is no longer required is identified for removal.
4. New access is determined based on the updated role.
5. Required approvals are obtained.
6. Approved access changes are implemented.
7. Conflicting or excessive entitlements are reviewed.
8. The completed change is recorded for assurance.

**Key controls:**

- Reassessment of existing access after role changes.
- Removal of obsolete entitlements.
- RBAC alignment.
- Segregation of Duties (SoD) validation.
- Business approval for additional access.
- Monitoring of overdue access changes.

A key governance principle is that a role change should not simply add new access to existing permissions. Access must be reassessed to prevent privilege accumulation.

## 6. Leaver Process

The Leaver process ensures that access is removed when employment or an engagement ends.

**Proposed workflow:**

1. An authorised termination or contract-expiry event is received.
2. The identity lifecycle status is updated.
3. Relevant access removal activities are initiated.
4. Directory, application and privileged access are revoked.
5. Active sessions and authentication methods are addressed according to security requirements.
6. Application owners confirm completion where required.
7. Exceptions and failed deprovisioning activities are escalated.
8. Completion evidence is retained.

**Key controls:**

- Timely deprovisioning based on termination type and effective date.
- Immediate escalation of high-risk or urgent termination cases.
- Revocation of privileged access.
- Application-level access removal validation.
- Monitoring of failed or delayed deprovisioning.
- Evidence retention and exception tracking.

## 7. Roles and Responsibilities

| Stakeholder | Responsibility |
|---|---|
| HR / Engagement Function | Maintains authoritative employment and engagement records |
| Line Manager | Confirms business access requirements |
| IAM Governance | Defines lifecycle policies, controls and service levels |
| IAM Operations | Executes and monitors identity lifecycle activities |
| Application Owner | Approves and validates application access |
| Information Security | Oversees security requirements and exceptions |
| Internal Audit | Independently assesses lifecycle control effectiveness |

## 8. Governance Metrics and Risk Indicators

**Key Performance Indicators (KPIs)**

| Metric | Measurement |
|---|---|
| Joiner provisioning SLA | Percentage of joiners provisioned within the defined SLA |
| Mover access update SLA | Percentage of role changes completed within SLA |
| Leaver deprovisioning SLA | Percentage of leavers whose access is removed within SLA |
| Approval compliance | Percentage of access changes with valid approvals |
| Lifecycle exception closure | Percentage of lifecycle exceptions resolved within the target period |

**Key Risk Indicators (KRIs)**

| Metric | Risk monitored |
|---|---|
| Active accounts belonging to terminated users | Potential unauthorised access |
| Delayed leaver deprovisioning | Exposure from retained access |
| Excessive access after role changes | Privilege accumulation |
| Unapproved access assignments | Access governance failure |
| Failed provisioning or deprovisioning events | Incomplete lifecycle execution |

Each metric should have an accountable owner, reporting frequency, threshold and escalation process.

## 9. Proposed Control Testing and Validation

The framework should be validated through representative lifecycle scenarios:

- New employee receives only approved role-based access.
- Contractor access is restricted by engagement duration.
- Department transfer triggers reassessment of existing access.
- Role change identifies and removes obsolete permissions.
- Termination triggers timely access revocation.
- Privileged access is included in leaver processing.
- Failed deprovisioning generates an exception for investigation.
- Lifecycle activities retain appropriate approval and completion evidence.

Testing should assess both process execution and the effectiveness of the underlying access controls.

## 10. Strategic Value and Leadership Perspective

A well-governed JML framework provides a foundation for enterprise access governance.

Its effectiveness depends on the quality of authoritative identity information, clearly defined ownership, timely business approvals, reliable provisioning processes and continuous monitoring.

The objective is not simply to automate account creation and removal. It is to ensure that access remains appropriate throughout the identity lifecycle, with measurable accountability and demonstrable control effectiveness.
