# Authentication and Credential Management Policy

**Document owner:** Head of Information Security  
**Policy custodian:** IAM Governance / Security Architecture  
**Approving authority:** Executive Management / delegated policy approval authority  
**Version:** 1.0 – Draft  
**Classification:** Internal  
**Effective date:** To be determined upon approval  
**Review frequency:** At least annually and following material changes  
**Status:** Proposed policy example

## 1. Purpose

This policy establishes requirements for authenticating users and protecting passwords, cryptographic credentials, authentication factors, tokens, secrets and other mechanisms used to establish identity.

## 2. Scope

This policy applies to authentication for organisational applications, cloud services, infrastructure, remote access, administrative interfaces, APIs, service accounts and workload identities.

## 3. Policy Requirements

### 3.1 Authentication Assurance

1. Authentication strength must reflect the sensitivity of the resource and the risk of the access activity.
2. MFA must be applied to access scenarios defined by the organisation's risk assessment and security standards.
3. Privileged access must meet the phishing-resistant MFA baseline established in the Privileged Access Management Policy.
4. Access to sensitive applications and high-risk transactions must use appropriate authentication safeguards.
5. Authentication mechanisms must be reviewed when security risks or platform capabilities change.
6. Authentication methods must be approved and supported by the organisation's security architecture.

### 3.2 Multi-Factor Authentication

1. MFA must use independent authentication factors where supported.
2. Authentication methods must be assessed for resistance to phishing, interception, replay and social engineering.
3. Simple push approval should not be treated as equivalent to phishing-resistant authentication.
4. SMS and voice-based one-time codes should not be the preferred method for privileged identities.
5. MFA exceptions must be formally approved, time-bound and monitored.
6. Authentication methods must be registered, changed and recovered through controlled processes.
7. Lost or suspected compromised authentication factors must be reported and revoked or replaced promptly.

### 3.3 Password Management

1. Passwords must be unique to organisational accounts and must not be shared.
2. Passwords must be stored and transmitted using approved secure mechanisms.
3. Passwords must not be embedded in scripts, configuration files or unsecured documents.
4. Default credentials must be changed before a system or service is placed into operational use.
5. Password resets must use an appropriately secured identity verification process.
6. Compromised or suspected compromised credentials must be changed or revoked promptly.
7. Password requirements must be aligned with current security guidance and the organisation's approved technical standard.
8. Passwords must not be transmitted through unapproved channels.

### 3.4 Secrets and Cryptographic Credentials

1. Application secrets, API keys, certificates and other machine credentials must have identifiable owners.
2. Credentials must be stored in approved secure secret-management facilities.
3. Credential access must be restricted to authorised identities and processes.
4. Expiry and renewal must be monitored.
5. Compromised credentials must be revoked or replaced.
6. Unused and obsolete credentials must be removed.
7. Credential rotation and renewal requirements must reflect risk, credential type and platform capability.
8. Private keys and sensitive credential material must be protected against unauthorised export or disclosure.

### 3.5 Session and Token Security

1. Session controls must reflect the sensitivity of the application and the risk of access.
2. Token issuance, lifetime, storage and revocation must be governed according to platform security requirements.
3. High-risk authentication events should trigger additional verification where supported.
4. Unauthorised session persistence must be prevented through appropriate security controls.
5. Compromised sessions and tokens must be addressed through the relevant incident response process.
6. Applications must avoid exposing tokens in logs, URLs or insecure client-side storage.

### 3.6 Workload Authentication

1. Workload identities must use approved authentication mechanisms.
2. Long-lived secrets should be avoided where a more secure supported mechanism is available.
3. Managed identities, certificates or other approved credential mechanisms should be selected based on security architecture and service capability.
4. Workload credentials must be protected from exposure in source code and logs.
5. Workload authentication must be included in identity and security monitoring.
6. Workload credential ownership, expiry and renewal responsibilities must be documented.

### 3.7 Authentication Monitoring

Relevant authentication events, including failures, suspicious sign-ins, privileged authentication and authentication method changes, must be monitored according to risk, system capability and applicable privacy requirements.

## 4. Roles and Responsibilities

- **Information Security:** defines authentication and credential protection requirements.
- **IAM and platform teams:** implement approved authentication controls and maintain identity services.
- **Application owners:** validate authentication requirements for their services.
- **Workload owners:** maintain machine credential ownership, protection and renewal.
- **Users:** protect authentication factors and report suspected compromise.
- **Security operations:** monitors and investigates relevant authentication events.

## 5. Exceptions

Exceptions must identify the affected identity or service, business reason, risk, compensating controls, approver, expiry and remediation plan. Exceptions affecting privileged authentication must receive enhanced scrutiny and approval under the privileged access governance process.

## 6. Compliance Monitoring

Compliance must be assessed through authentication configuration reviews, privileged MFA coverage, credential inventory checks, secret exposure assessments, authentication monitoring and incident analysis.

## 7. Non-Compliance

Suspected credential misuse, unauthorised sharing or circumvention of authentication controls must be investigated and addressed through applicable security and disciplinary processes.

## 8. Review and References

This policy must be reviewed at least annually and following material changes. References include the Information Security Policy, Access Control Policy, IAM Policy, Privileged Access Management Policy, applicable regulatory requirements and relevant ISO/IEC and NIST guidance.
