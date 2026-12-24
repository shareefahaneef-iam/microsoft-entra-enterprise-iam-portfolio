# Module 05 — Privileged Access Management (PAM)

**Classification:** Architecture and Governance Design  
**Scenario:** Hypothetical financial services organisation  
**Technology alignment:** Microsoft Entra ID Privileged Identity Management (PIM), Microsoft Entra ID Governance and SailPoint IdentityIQ

## 1. Executive Summary

Privileged accounts provide elevated access to critical systems, infrastructure, applications and sensitive information. If these accounts are misused, compromised or inadequately governed, they can expose an organisation to significant operational, financial and security risks.

This module presents a proposed Privileged Access Management (PAM) governance framework covering privileged identity management, controlled elevation, approval, monitoring, periodic reviews, emergency access and remediation.

## 2. Business Objectives

- Reduce standing and excessive privileged access.
- Ensure elevated permissions are granted only when required.
- Establish clear ownership and accountability for privileged accounts.
- Enforce approval, authentication and time-bound access controls.
- Improve monitoring and traceability of privileged activities.
- Strengthen protection of critical systems and sensitive information.
- Establish measurable oversight of privileged access risk.

## 3. Scope

The proposed framework covers:

- Entra ID administrative roles.
- Azure resource and subscription privileges.
- Privileged application and enterprise application permissions.
- Server, database and infrastructure administrator accounts.
- Service desk and delegated administration privileges.
- Emergency or break-glass accounts.
- Third-party and outsourced administrator access.
- Privileged access exceptions and standing assignments.

Workload identity governance, including application identities and service principals, is addressed in greater detail in Module 13.

## 4. Privileged Access Governance Model

The proposed governance model follows these principles:

| Principle | Governance requirement |
|---|---|
| Least privilege | Grant only the minimum permissions required |
| Just-in-time access | Activate elevated access only when needed |
| Time-bound access | Set an approved activation duration |
| Approval-based elevation | Require approval for designated high-risk roles |
| Strong authentication | Apply appropriate MFA and authentication controls |
| Separation of duties | Prevent incompatible privileged responsibilities |
| Accountability | Maintain identifiable ownership and activity records |
| Periodic certification | Regularly validate privileged access assignments |

## 5. Privileged Access Lifecycle

1. **Identification:** Identify privileged accounts, administrative roles, sensitive entitlements and their business or technical owners.
2. **Access request:** The administrator or authorised user requests the required privileged role, providing business justification and duration.
3. **Risk assessment and approval:** Validate the requested permission, business need, risk classification, SoD implications and approval requirements.
4. **Controlled activation:** Activate eligible access using the approved elevation process, with required authentication and approval controls.
5. **Monitoring:** Monitor privileged activity and identify unusual access patterns, policy violations and suspicious behaviour.
6. **Deactivation and review:** Ensure temporary privileges expire or are removed, and periodically certify continued eligibility.

## 6. Microsoft Entra Privileged Identity Management (PIM)

Microsoft Entra PIM can support controlled and time-bound administrative access for supported Entra roles and Azure resources.

| PIM capability | Governance purpose |
|---|---|
| Eligible assignments | Users can be authorised to activate roles when required rather than holding permanent active access |
| Time-bound activation | Limits the duration of elevated permissions |
| Approval workflow | Requires designated approval for selected role activations |
| MFA requirements | Strengthens authentication before privileged activation |
| Justification | Records the reason for requesting elevated access |
| Activation notifications | Supports awareness of privileged role activation |
| Access reviews | Supports periodic validation of privileged role assignments |
| Audit history | Provides records of role assignment and activation activity |

These capabilities depend on licensing, role type, resource scope and configuration.

## 7. Privileged Account Classification

| Account category | Example | Governance approach |
|---|---|---|
| Directory administrator | Global Administrator | Highly restricted, eligible assignment and approval |
| Infrastructure administrator | Azure subscription administrator | Scoped access and time-bound elevation |
| Application administrator | Enterprise application administrator | Application ownership and least privilege |
| Server administrator | Windows server administrator | Controlled privileged account and activity monitoring |
| Database administrator | Production database administrator | Restricted access and activity accountability |
| Emergency account | Break-glass administrator | Strictly controlled emergency access and periodic validation |
| Third-party administrator | External support engineer | Sponsor approval, restricted scope and defined expiry |

## 8. Privileged Access Approval Matrix

The following is an illustrative approval model.

| Privileged access | Required approval |
|---|---|
| Standard administrative role | Manager and role owner |
| High-risk directory role | Designated security or IAM approver |
| Production infrastructure access | Infrastructure owner and authorised approver |
| Database administration | Database owner and relevant security approver |
| Third-party privileged access | Internal sponsor and application or infrastructure owner |
| Emergency access | Emergency access policy, followed by retrospective review |

Approval requirements should be based on role criticality and organisational risk policy.

## 9. Emergency and Break-Glass Access

Emergency accounts provide a controlled recovery mechanism when normal privileged access processes are unavailable.

Proposed controls:

- Maintain a restricted number of emergency accounts.
- Store credentials using an appropriately protected mechanism.
- Apply monitoring and alerting for emergency account usage.
- Limit use to documented emergency circumstances.
- Notify designated security and IAM stakeholders.
- Perform retrospective review after each use.
- Periodically validate account readiness and ownership.
- Investigate unauthorised or unexplained activity.

Emergency accounts should not become a routine alternative to approved privileged access processes.

## 10. Privileged Access Review and Recertification

Privileged access should be reviewed more frequently than ordinary business access, based on risk.

| Review activity | Proposed frequency |
|---|---|
| Active privileged assignments | Monthly |
| Eligible privileged assignments | Quarterly |
| Emergency account ownership and readiness | Quarterly |
| Third-party privileged access | Monthly |
| Privileged access exceptions | Monthly |
| High-risk administrative entitlements | Monthly |

Reviewers should confirm business justification, continued eligibility, role appropriateness, ownership and any required remediation.

## 11. Privileged Access Monitoring and Control Validation

The proposed monitoring framework should identify:

- Unusual privileged role activations.
- Privileged access outside approved periods.
- Repeated failed activation attempts.
- Unauthorised changes to administrative role assignments.
- Unexplained emergency account usage.
- Privileged access retained after employment or role changes.
- Unapproved standing administrative permissions.
- Inactive privileged accounts and expired third-party access.

Control validation should confirm that approval, authentication, activation duration, deactivation, monitoring and review requirements operate as intended.

## 12. Management KPIs and KRIs

### Key Performance Indicators (KPIs)

- Percentage of privileged assignments using eligible rather than permanent active access.
- Percentage of privileged activations completed with required approval.
- Percentage of privileged access reviews completed within SLA.
- Percentage of privileged accounts with assigned business and technical owners.
- Percentage of third-party privileged accounts reviewed within the required period.
- Percentage of emergency account checks completed on schedule.

### Key Risk Indicators (KRIs)

- Number of standing privileged assignments.
- Number of privileged accounts without identified owners.
- Number of overdue privileged access reviews.
- Number of unapproved privileged role activations.
- Number of expired third-party accounts retaining access.
- Number of emergency account activations requiring investigation.
- Number of privileged access exceptions beyond their expiry date.

## 13. Roles and Responsibilities

| Stakeholder | Responsibility |
|---|---|
| IAM Governance | Defines privileged access standards and oversees governance |
| Information Security | Defines security requirements and monitors privileged risks |
| Business or Application Owner | Confirms business need and access ownership |
| Privileged User | Uses elevated access only for approved activities |
| IT Operations | Implements approved privileged access changes |
| PAM Administrator | Administers privileged access controls and monitoring |
| Risk and Compliance | Provides independent oversight and assurance |
| Internal Audit | Assesses control design and operating effectiveness |

## 14. Technology Alignment

| Capability | Microsoft Entra ID / PIM | SailPoint IdentityIQ |
|---|---|---|
| Privileged role governance | Supports eligible and active role assignments for supported resources | Supports identity governance and entitlement certification through configured integrations |
| Access requests | Supports configured role activation workflows | Supports access request and approval workflows |
| Approval governance | Supports approval for eligible PIM activations | Supports configured approval policies |
| Access certification | Supports privileged role access reviews | Supports certification campaigns |
| Lifecycle governance | Supports identity lifecycle and role assignment capabilities | Supports identity lifecycle and access governance |
| Governance reporting | Provides supported role and review information | Provides configured access governance reporting |

PAM vaulting, session recording and privileged credential rotation may require dedicated PAM capabilities and integrations beyond Entra PIM and SailPoint.

## 15. Strategic Value and Leadership Perspective

A mature PAM programme reduces the exposure created by permanent administrative permissions and uncontrolled privileged accounts.

The governance model enables management to understand who has privileged access, why it is required, how it is approved, when it is used and whether it remains appropriate.

By combining controlled elevation, periodic certification, emergency access governance and measurable risk indicators, IAM can provide stronger assurance over access to the organisation's most critical resources.

---

**Portfolio classification:** Architecture and Governance Design. All scenarios and proposed processes are hypothetical and are not representations of a production implementation.
