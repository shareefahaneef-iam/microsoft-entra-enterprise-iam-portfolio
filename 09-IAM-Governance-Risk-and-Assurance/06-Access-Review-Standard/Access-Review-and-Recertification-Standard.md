# Access Review and Recertification Standard

**Document owner:** Head of Information Security  
**Standard custodian:** IAM Governance  
**Approving authority:** As defined by the organisation's policy and standards governance framework  
**Version:** 1.0 – Draft  
**Classification:** Internal  
**Effective date:** To be determined upon approval  
**Review frequency:** At least annually and following material changes  
**Status:** Proposed standard example

## 1. Purpose

This standard establishes minimum requirements for periodic and event-driven reviews of user access, privileged access, application entitlements and workload identity permissions. It is intended to ensure that access remains appropriate, authorised and aligned with current business responsibilities.

## 2. Scope

This standard applies to:
- Employee, contractor and third-party access.
- Sensitive application access.
- Privileged and administrative access.
- Business roles and high-risk entitlements.
- Segregation-of-duties conflicts.
- Service principals, managed identities and other workload identities.

## 3. Minimum Requirements

### 3.1 Review Coverage

Access reviews must cover the identity and access populations relevant to the organisation's risk profile. Review scope must include the identity, assigned role or entitlement, target application or resource, owner and access risk where those attributes are available.

### 3.2 Review Frequency

The following frequencies are proposed minimum design requirements for the hypothetical organisation. Actual frequencies must be approved through the organisation's risk governance process and may be more frequent where required by regulation, risk or business criticality.

| Access category | Proposed minimum frequency |
|---|---|
| Critical privileged access | Monthly |
| Other privileged access | Quarterly |
| High-risk financial or sensitive application access | Quarterly |
| Standard business application access | Semi-annually |
| Low-risk application access | Annually |
| Workload identity permissions and ownership | Quarterly |
| Access exceptions | At least quarterly, and before expiry |

### 3.3 Reviewer Responsibilities

1. Business managers validate whether access remains appropriate for the individual's responsibilities.
2. Application owners validate application-specific entitlements and high-risk permissions.
3. Privileged access owners validate continued administrative access.
4. Workload identity owners validate purpose, permissions, credentials and ownership.
5. Reviewers must not certify access solely because it was previously approved.
6. Reviewers must disclose conflicts of interest and request reassignment where they cannot provide an independent decision.

### 3.4 Review Outcomes

Each review item must result in one of the following documented decisions:
- Retain access.
- Remove access.
- Modify access.
- Escalate for investigation.
- Record an approved exception.

Decisions must be attributable to the reviewer and retained with the review record.

### 3.5 Mover-Event Reviews

A material change in department, job responsibilities, role or reporting function must trigger a targeted access reassessment.

The process should:
1. Identify the organisational change through the authoritative source.
2. Determine which existing access may no longer be required.
3. Obtain validation from the previous manager or relevant existing access owner.
4. Obtain approval for new access from the new manager or relevant owner.
5. Assess role changes and SoD conflicts.
6. Remove obsolete access and provision newly approved access.
7. Record the decision and confirm closure.

A job-title change alone does not automatically establish that access must change. The reassessment must consider the actual change in duties and responsibilities.

### 3.6 Remediation Timelines

The following are proposed governance targets for the hypothetical organisation, not universal regulatory deadlines.

| Finding | Proposed target |
|---|---|
| Critical unauthorised access | Immediate restriction and escalation |
| High-risk inappropriate access | Removal within 1 business day |
| Other inappropriate access | Removal within 5 business days |
| Unresponsive reviewer | Escalation to the designated management owner |
| Unresolved review item | Tracked until documented closure |

Where the target cannot be met, the responsible owner must document the reason, interim risk treatment and revised completion date. Critical risks must be escalated without delay.

### 3.7 Evidence and Record Retention

Review records must identify:
- Review period and population.
- Identity and access item reviewed.
- Reviewer and decision.
- Date of decision.
- Remediation action, responsible owner and closure date.
- Exception or escalation reference, where applicable.

Records must be retained in accordance with the organisation's approved records retention schedule and applicable requirements.

### 3.8 Completion and Escalation

1. Review campaigns must have an accountable owner, defined population, due date and escalation path.
2. Incomplete reviews, overdue remediation and repeated reviewer non-responsiveness must be escalated through IAM governance reporting.
3. Review completion must not be reported as effective solely because reviewers submitted decisions; required removals and modifications must also be tracked to closure.
4. Review populations must be reconciled to authoritative identity and application sources where practicable.

### 3.9 Quality Assurance

IAM governance should perform quality checks over review scope, reviewer assignment, decision quality, remediation and closure records. Repeated weaknesses must be assessed for root cause and corrective action.

## 4. Roles and Responsibilities

- **IAM governance:** defines review requirements, coordinates campaigns and monitors completion.
- **Business managers:** validate access aligned to current job responsibilities.
- **Application owners:** validate application entitlements and access risk.
- **Privileged access owners:** validate privileged assignments and administrative permissions.
- **Workload owners:** validate non-human identity purpose, permissions and ownership.
- **IAM operations:** executes approved access remediation and records completion.
- **Information Security:** oversees high-risk exceptions and control weaknesses.

## 5. Exceptions

Any deviation from this standard must be documented, risk-assessed, approved by the appropriate authority, assigned an expiry date and monitored until closure.

## 6. Compliance Monitoring

Compliance must be measured using campaign completion, overdue decisions, remediation SLA performance, repeat findings, mover-event review completion and the quality of review records.

## 7. Review and References

This standard must be reviewed at least annually and following material changes. References include the Access Control Policy, IAM Policy, Privileged Access Management Policy, applicable regulatory requirements and the organisation's records retention standard.
