# Access Control Policy

**Document owner:** Head of Information Security  
**Policy custodian:** IAM Governance  
**Approving authority:** Executive Management / delegated policy approval authority  
**Version:** 1.0 – Draft  
**Classification:** Internal  
**Effective date:** To be determined upon approval  
**Review frequency:** At least annually and following material changes  
**Status:** Proposed policy example

## 1. Purpose

This policy establishes mandatory requirements for controlling access to organisational information, systems, applications, infrastructure and technology resources. Its objective is to ensure that access is granted only to authorised identities, reflects legitimate business requirements and remains appropriate throughout the access lifecycle.

## 2. Scope

This policy applies to human and non-human identities accessing organisational resources, including employees, contractors, third parties, administrators, service accounts, application identities and managed identities.

## 3. Policy Requirements

### 3.1 Access Authorisation

1. Access must be supported by a legitimate business requirement.
2. Access must be approved by the appropriate business or application owner before provisioning, except where an approved emergency process applies.
3. Approval authority must be appropriate to the sensitivity and risk of the requested access.
4. Access must not be granted solely on the basis of a job title without validating actual business responsibilities and entitlement requirements.
5. Access assignments must be traceable to an approved request, role or other authorised source.
6. Requests for sensitive or privileged access must receive the additional approvals required by the relevant control framework.
7. Approval must be obtained from an authorised individual who is not approving access outside their delegated authority.

### 3.2 Least Privilege and Need-to-Know

1. Access must be limited to the minimum permissions necessary to perform assigned responsibilities.
2. Read, create, modify, approve and administrative permissions must be distinguished where technically supported.
3. Broad or unrestricted access must be avoided unless specifically justified and approved.
4. Access to sensitive information must be restricted to authorised personnel with a valid business requirement.
5. Access must not be retained merely because it was previously approved.
6. High-risk permissions must be subject to enhanced approval and review.

### 3.3 Unique Identities and Accountability

1. Individual users must have unique identities wherever technically and operationally feasible.
2. Shared accounts must be restricted and subject to documented ownership, approval, compensating controls and monitoring.
3. Generic or shared identities must not be used to circumvent individual accountability.
4. Activities performed using privileged or shared identities must be attributable to an authorised individual where feasible.
5. Credentials and authentication factors must not be shared between users.

### 3.4 Role-Based Access and Segregation of Duties

1. Business roles should be defined using approved responsibilities and business processes.
2. Role assignments must be reviewed when responsibilities materially change.
3. Conflicting access combinations must be identified and managed through SoD controls.
4. High-risk combinations must be prevented or subject to documented exception approval and compensating controls.
5. Entitlements must have accountable business and technical owners.
6. Role and entitlement definitions must be reviewed when applications or business processes change.

### 3.5 Access Changes

1. Access must be reassessed when an individual changes department, job responsibilities, role or reporting function.
2. Access associated with previous responsibilities must be identified and removed where no longer required.
3. New access must be approved according to the applicable authority matrix.
4. Access must not accumulate across successive roles without reassessment.
5. Material organisational changes must trigger appropriate access governance activities.
6. Where a change event is not processed automatically, an accountable function must ensure that the access reassessment is initiated.

### 3.6 Access Revocation

1. Access must be revoked when employment, contractual engagement or business need ends.
2. Terminated identities must be disabled or otherwise restricted in accordance with the approved leaver process.
3. Relevant application, privileged and remote access must be included in revocation activities.
4. Failed or delayed revocation must be escalated and tracked until closure.
5. Access revocation must be supported by appropriate records.
6. Where immediate revocation is required due to security risk, the relevant incident or emergency process must be followed.

### 3.7 Privileged Access

1. Privileged access must be separately identified and governed.
2. Administrative access must be restricted to authorised personnel.
3. Strong authentication and enhanced monitoring must be applied according to risk.
4. Temporary or just-in-time access should be used where supported and appropriate.
5. Privileged access must be periodically reviewed.
6. Detailed privileged access requirements are defined in the Privileged Access Management Policy.

### 3.8 Access Reviews

1. Access must be reviewed at defined intervals according to risk.
2. High-risk, sensitive and privileged access must receive enhanced review attention.
3. Reviewers must validate business need rather than simply confirm that access exists.
4. Access that is no longer required must be removed within the defined remediation SLA.
5. Review completion and remediation must be recorded.
6. Event-driven reviews must be initiated following material changes to user responsibilities.

### 3.9 Logging and Monitoring

Access-related events must be logged and monitored according to information security requirements and system capability. This includes access changes, privileged activities, authentication events and relevant access failures. Logs must be protected and retained in accordance with approved requirements.

### 3.10 Third-Party Access

1. Third-party access must be sponsored by an accountable internal owner.
2. Access must be restricted to the approved service requirement and duration.
3. Third-party access must be reviewed periodically and when the engagement changes.
4. Access must be removed promptly at the end of the engagement or when no longer required.

## 4. Roles and Responsibilities

- **Business owners:** approve business access and validate continuing need.
- **Application owners:** maintain entitlement definitions, access ownership and application-specific approval requirements.
- **IAM operations:** execute authorised access changes and maintain processing records.
- **Information Security:** defines access control requirements and monitors compliance.
- **HR / People function:** provides authoritative employment and organisational change information.
- **Technology owners:** maintain technical access controls and logging.
- **Users:** protect credentials and report inappropriate or unexpected access.

## 5. Exceptions

Any deviation from this policy must be supported by a documented risk assessment, business justification, compensating controls, authorised approval and expiry date. Exceptions must be recorded and reviewed before expiry.

## 6. Compliance Monitoring

Compliance must be assessed through access reviews, provisioning samples, leaver testing, role and entitlement assessments, SoD monitoring, privileged access reviews and audit activities. Control weaknesses must be assigned owners and tracked to closure.

## 7. Non-Compliance

Violations may result in access restriction, disciplinary action, contractual remedies or other measures under applicable organisational procedures.

## 8. Review and References

This policy must be reviewed at least annually and following material changes. References include the Information Security Policy, IAM Policy, Privileged Access Management Policy, Access Review and Recertification Standard, applicable regulatory requirements and ISO/IEC 27001 and ISO/IEC 27002.
