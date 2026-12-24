# Privileged Access Management Policy

**Document owner:** Head of Information Security  
**Policy custodian:** IAM Governance / Privileged Access Governance  
**Approving authority:** Executive Management / delegated policy approval authority  
**Version:** 1.0 – Draft  
**Classification:** Internal  
**Effective date:** To be determined upon approval  
**Review frequency:** At least annually and following material changes  
**Status:** Proposed policy example

## 1. Purpose

This policy establishes enhanced governance and security requirements for privileged access to organisational systems, applications, infrastructure, databases, cloud environments and security services. Privileged access presents elevated risk because it may allow users to change security configurations, access sensitive information, modify business records or affect service availability.

## 2. Scope

This policy applies to permanent and temporary administrators, privileged business users, emergency accounts, third-party administrators, service accounts and other identities with elevated permissions.

## 3. Policy Requirements

### 3.1 Privileged Access Identification

1. Privileged identities and permissions must be identified and classified.
2. Privileged access must have an accountable business owner and technical owner.
3. Privileged roles must be assigned according to documented responsibilities.
4. Administrative permissions must not be granted to standard user accounts unless justified and controlled.
5. Privileged access inventories must be maintained and periodically reconciled.
6. Privileged access must be classified according to the systems and functions it can affect.

### 3.2 Approval and Assignment

1. Privileged access must require formal authorisation from the designated owner.
2. Approval must consider business necessity, risk and SoD implications.
3. Permanent privileged assignments must be minimised.
4. Eligible or just-in-time assignments should be preferred where supported.
5. Privileged access must have a defined duration or review requirement.
6. Access must be removed when no longer required.
7. Emergency access must follow the separately defined emergency access process.

### 3.3 Authentication

1. Privileged identities must use phishing-resistant MFA as the required baseline wherever supported by the relevant platform and authentication architecture.
2. Approved phishing-resistant methods may include appropriately configured FIDO2 security keys, passkeys and certificate-based authentication.
3. Weaker authentication methods must not be used for privileged access unless a formally approved exception exists.
4. Authentication controls must be validated periodically.
5. Emergency access must be protected by documented compensating controls and monitoring.
6. Authentication exceptions must be recorded, approved, time-bound and periodically reassessed.

### 3.4 Privileged Access Activation

Where supported, privileged role activation should require:
- Strong authentication.
- Business justification.
- Approval for designated high-risk roles.
- Defined activation duration.
- Notification and audit logging.
- Post-activation review where warranted by risk.

### 3.5 Monitoring and Accountability

1. Privileged activity must be logged and monitored according to system capability and risk.
2. Suspicious or unauthorised administrative activity must be investigated.
3. Privileged access changes must be traceable to an authorised request or approved governance process.
4. Emergency use must be reviewed after the event.
5. Logs must be protected from unauthorised modification.
6. Monitoring must include relevant role assignments, activations, changes and administrative activity.

### 3.6 Emergency and Break-Glass Access

1. Emergency accounts must be restricted to defined recovery or continuity scenarios.
2. Their credentials and access must be protected against unauthorised use.
3. Emergency accounts must be monitored and periodically tested under controlled conditions.
4. Each use must be recorded, justified and reviewed after the event.
5. Unused emergency accounts and credentials must be assessed periodically.
6. Emergency access must not be used as a routine alternative to normal privileged access governance.

### 3.7 Third-Party Privileged Access

Third-party administrative access must be sponsored, authorised, limited in scope and duration, monitored according to risk and removed when the engagement or business need ends.

### 3.8 Periodic Review

Privileged access must be reviewed at a frequency determined by risk. Reviewers must validate the business requirement, role appropriateness, ownership and continued need. Inappropriate access must be removed and remediation tracked to closure.

### 3.9 Credential and Session Protection

Privileged credentials, tokens, certificates and sessions must be protected using approved security mechanisms. Where credential vaulting, session recording or automated credential rotation is required, the organisation must use appropriate dedicated capabilities and operating controls.

## 4. Roles and Responsibilities

- **Privileged access owners:** approve and validate privileged access.
- **IAM/PAM operations:** administer approved assignments and maintain records.
- **Technology owners:** maintain privileged access controls and monitoring.
- **Information Security:** oversees policy compliance, risk and exceptions.
- **Business managers:** validate continuing business need.
- **Internal Audit:** independently assesses control effectiveness within its mandate.

## 5. Exceptions

Any exception to privileged access requirements must have an explicit risk assessment, compensating controls, authorised approval, accountable owner and expiry date. High-risk exceptions must be escalated according to delegated risk authority.

## 6. Compliance Monitoring

Assurance should assess privileged access inventories, assignment approvals, assignment duration, activation records, MFA coverage, access reviews, emergency account usage and remediation of identified weaknesses.

## 7. Non-Compliance

Unauthorised privileged access or misuse of administrative permissions must be investigated and addressed through the applicable incident, disciplinary and risk governance processes.

## 8. Review and References

This policy must be reviewed at least annually and following material changes. References include the Information Security Policy, Access Control Policy, Authentication and Credential Management Policy, applicable regulatory requirements and the organisation's privileged access standards.
