# Identity and Access Management Policy

**Document owner:** Head of Information Security  
**Policy custodian:** IAM Governance  
**Approving authority:** Executive Management / delegated policy approval authority  
**Version:** 1.0 – Draft  
**Classification:** Internal  
**Effective date:** To be determined upon approval  
**Review frequency:** At least annually and following material changes  
**Status:** Proposed policy example

## 1. Purpose

This policy defines governance requirements for managing digital identities and their access to organisational resources throughout the identity lifecycle. It establishes consistent requirements for identity creation, maintenance, role changes, access assignment, periodic validation and deactivation.

## 2. Scope

This policy applies to:
- Employees and temporary personnel.
- Contractors, consultants and third parties.
- Privileged and administrative users.
- Application and service identities.
- Workload identities, including service principals and managed identities.
- Identity repositories, directories and connected business applications.

## 3. Policy Requirements

### 3.1 Identity Governance and Ownership

1. Every identity must have an identifiable purpose and accountable owner.
2. Human identities must be associated with an authoritative employment or engagement record where applicable.
3. Non-human identities must have a documented business purpose, technical owner and accountable business owner.
4. Identity records must contain sufficient attributes to support access decisions and governance.
5. Duplicate, orphaned, dormant and unidentified identities must be identified and investigated.
6. Identity ownership and lifecycle responsibilities must be documented.
7. Identity data must be protected against unauthorised modification.

### 3.2 Joiner Lifecycle

1. Identity creation must be based on an authorised employment or engagement event.
2. Identity attributes must be validated against an authoritative source.
3. Access must be assigned using approved roles, entitlement mappings and business approvals.
4. Access must be provisioned only after the required authorisation.
5. High-risk access must receive additional approval and control validation.
6. Provisioning failures must be recorded and resolved through an approved process.
7. Identity creation and initial access assignment must be traceable to the originating event and approvals.

### 3.3 Mover Lifecycle

1. Material changes to department, job title, role, responsibilities or legal entity must trigger reassessment of access.
2. Access associated with previous responsibilities must be identified.
3. New access must be justified and approved before assignment.
4. Obsolete access must be removed within the applicable SLA.
5. SoD conflicts must be assessed before new access is granted.
6. The process must retain evidence of access changes and approvals.
7. A title change alone must not be treated as conclusive evidence of a change in access need; actual duties and responsibilities must be considered.

### 3.4 Leaver Lifecycle

1. Identity deactivation must be triggered by an authorised termination or engagement-end event.
2. Access to relevant directories, applications, infrastructure and remote services must be revoked.
3. Privileged and emergency access arrangements must be reviewed where relevant.
4. Access removal failures must be escalated.
5. The organisation must maintain records of completed and outstanding deprovisioning actions.
6. Retention of information or accounts for legal, regulatory or business reasons must be separately authorised and controlled.

### 3.5 Role and Entitlement Management

1. Business roles must reflect approved responsibilities.
2. Each role must have an accountable owner.
3. Role membership and entitlements must be reviewed periodically.
4. Role changes must follow documented governance and approval requirements.
5. Entitlement definitions must identify the associated application, permission, risk and ownership.
6. SoD conflicts must be documented and monitored.
7. Access granted outside standard roles must have a documented business justification and approval.

### 3.6 Identity Data Quality

Identity attributes must be sufficiently accurate, complete and current to support access governance. Data quality issues affecting access decisions must be investigated and corrected. Authoritative sources, data ownership and reconciliation responsibilities must be documented.

### 3.7 Non-Human and Workload Identities

1. Application and workload identities must have an approved purpose and assigned owners.
2. Permissions must be scoped to the minimum required resources and actions.
3. Credentials must be protected, renewed or rotated according to the applicable standard and technology capability.
4. Unused identities and obsolete credentials must be identified and removed.
5. Ownership and permission reviews must occur at defined intervals.
6. Interactive sign-in and human use of non-human identities must be restricted unless specifically justified and controlled.
7. Workload identity inventory records must include purpose, owner, authentication method, permissions and lifecycle status.

### 3.8 Identity Governance Technology

IAM and identity governance platforms must be governed through approved architecture, change management, access restrictions, monitoring and periodic control validation. Integrations with authoritative sources and connected applications must be subject to ownership, security and change controls.

## 4. Roles and Responsibilities

- **IAM governance:** maintains the IAM framework, policies and standards and monitors compliance.
- **HR / authoritative source owners:** maintain lifecycle information and communicate relevant changes.
- **Business managers:** validate role requirements and business access.
- **Application owners:** maintain application entitlement definitions and approve access within delegated authority.
- **Technology teams:** maintain identity platforms, integrations and technical safeguards.
- **Workload owners:** maintain the business purpose, technical ownership and permissions of non-human identities.
- **Information Security:** oversees security requirements, risk and policy exceptions.
- **Internal Audit:** provides independent assurance within its mandate.

## 5. Exceptions

Exceptions must follow the approved risk acceptance process and identify the affected identity or process, business justification, risk, compensating controls, authorised approver, expiry date and remediation plan.

## 6. Compliance Monitoring

Compliance is assessed through lifecycle testing, identity inventory reconciliation, access reviews, entitlement governance, identity data quality checks and assurance activities. Identified weaknesses must be tracked to closure.

## 7. Non-Compliance

Non-compliance may result in access restriction, corrective action, disciplinary measures or other actions in accordance with organisational procedures and applicable obligations.

## 8. Review and References

This policy must be reviewed at least annually and following material changes. References include the Information Security Policy, Access Control Policy, Access Review and Recertification Standard, Privileged Access Management Policy, applicable regulatory requirements and ISO/IEC 27001 and ISO/IEC 27002.
