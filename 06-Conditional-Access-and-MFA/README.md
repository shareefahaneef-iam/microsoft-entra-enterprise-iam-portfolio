# Module 06 – Conditional Access & Multi-Factor Authentication (MFA)

**Portfolio Classification:** Architecture and Governance Design  
**Primary Technology:** Microsoft Entra ID  
**Related Capabilities:** Conditional Access, Microsoft Entra ID Protection, Authentication Methods, Authentication Strengths and Sign-in Logs

## 1. Executive Summary

Conditional Access is a central component of an enterprise identity security strategy. It enables organisations to make access decisions based on identity, application, device status, location, sign-in risk and other contextual signals.

This module presents a proposed Conditional Access and MFA governance framework for a hypothetical financial services organisation. The objective is to reduce unauthorised access, strengthen authentication, protect privileged accounts and establish consistent access policies across the enterprise.

The design follows a Zero Trust approach: access should be explicitly verified, least privilege should be maintained, and authentication decisions should consider relevant risk signals.

A key control principle is that **all privileged administrators and users performing sensitive administrative activities should use phishing-resistant MFA wherever supported**. This is a stronger baseline than ordinary workforce MFA.

## 2. Business Scenario

A hypothetical financial services organisation operates a hybrid workforce consisting of employees, contractors, IT administrators and third-party service providers.

The organisation provides access to Microsoft 365, enterprise applications, cloud services and business-critical systems.

The existing access model presents several governance challenges:

- Inconsistent MFA enforcement across applications.
- Different authentication requirements for standard users and privileged administrators.
- Access attempts from unmanaged or non-compliant devices.
- Sign-ins from unfamiliar locations and potentially risky environments.
- Limited consistency in access policy ownership and periodic review.
- Exceptions that may remain active longer than necessary.

The organisation requires a centrally governed access policy model that balances security, regulatory expectations and business usability.

## 3. Business Objectives

The proposed framework aims to:

1. Enforce MFA for workforce and privileged identities.
2. Require phishing-resistant authentication for privileged administrators wherever supported.
3. Apply stronger authentication requirements to sensitive administrative activities, including privileged role activation.
4. Restrict access from unmanaged or non-compliant devices where appropriate.
5. Evaluate sign-in risk and user risk using available identity protection capabilities.
6. Establish consistent access policies across enterprise applications.
7. Reduce reliance on passwords as the only authentication factor.
8. Govern policy exceptions through formal approval and periodic review.
9. Improve visibility of authentication and access-related risks.

## 4. Scope

The proposed governance model covers:

| Area | Scope |
|---|---|
| Workforce identities | Employees and contractors |
| Privileged identities | Directory, cloud, infrastructure and application administrators |
| Applications | Microsoft 365 and enterprise-integrated applications |
| Authentication | MFA and approved authentication methods |
| Device security | Device compliance and management status |
| Location | Trusted and untrusted network locations |
| Sign-in risk | Risk-based access decisions where licensed |
| Exceptions | Approved and time-bound policy exclusions |
| Monitoring | Sign-in activity, policy outcomes and exceptions |

Workload identities require separate governance controls and should not be treated as ordinary human-user MFA scenarios.

## 5. Proposed Conditional Access Architecture

The proposed design uses Microsoft Entra Conditional Access as the central policy decision layer.

The access decision considers:

- Who is requesting access?
- Which application or resource is being accessed?
- Where is the sign-in originating?
- Is the device compliant or managed?
- Is the sign-in associated with detected risk?
- Does the identity hold privileged permissions?
- What authentication strength is required?

The resulting policy decision may require MFA, require a compliant device, restrict access, block access or allow access when the defined conditions are satisfied.

### Proposed access decision flow

1. User attempts to access an enterprise application.
2. Microsoft Entra evaluates the applicable Conditional Access policies.
3. Identity, application, device, location and risk conditions are assessed.
4. Required authentication and access controls are applied.
5. Access is allowed, restricted or blocked according to policy.
6. Sign-in and policy outcomes are available for monitoring and governance.

## 6. Proposed Conditional Access Policy Framework

The following policies represent a proposed enterprise baseline.

| Policy ID | Policy | Target population | Proposed control |
|---|---|---|---|
| CA-001 | Workforce MFA | All workforce users | Require MFA |
| CA-002 | Privileged Administrator Protection | Privileged administrators and sensitive administrative roles | Require phishing-resistant authentication strength |
| CA-003 | Privileged Role Activation | Users activating privileged roles through PIM | Require the approved strong authentication method and applicable activation controls |
| CA-004 | Unmanaged Device Restriction | Users accessing selected corporate resources | Require compliant device or apply an approved alternative control |
| CA-005 | Legacy Authentication Restriction | Workforce identities | Block legacy authentication protocols |
| CA-006 | High-Risk Sign-in Protection | Users with detected high sign-in risk | Require risk remediation or block access according to risk policy |
| CA-007 | High-Risk User Protection | Users identified as high risk | Require secure remediation, including credential protection measures |
| CA-008 | External Access Governance | External users | Apply appropriate MFA and access restrictions |
| CA-009 | Emergency Access Exclusion Governance | Approved emergency accounts | Maintain tightly controlled exclusions with monitoring and periodic validation |

Policy applicability depends on the organisation's licensing, application support, device-management capabilities and identity architecture.

## 7. Multi-Factor Authentication Governance

MFA requires users to provide additional verification beyond their primary authentication factor.

The proposed authentication governance model distinguishes between ordinary workforce access and privileged access.

### 7.1 Authentication method governance

The organisation should define approved authentication methods based on security strength, usability and operational requirements.

Examples include:

- FIDO2 security keys.
- Passkeys, where supported and configured to provide phishing-resistant authentication.
- Certificate-based authentication, where appropriately designed and managed.
- Microsoft Authenticator.
- Other organisation-approved authentication methods.

SMS and voice-based methods should be assessed against the organisation's authentication standards and risk appetite rather than automatically treated as equivalent to phishing-resistant methods.

### 7.2 Authentication strength

Authentication strength policies can be used to require specific combinations of authentication methods.

Proposed approach:

| User category | Authentication requirement |
|---|---|
| Standard workforce | Approved MFA methods |
| Privileged administrators | Phishing-resistant MFA |
| Sensitive administrative activities | Phishing-resistant MFA, including applicable privileged role activation |
| High-risk access scenarios | Stronger authentication and risk remediation |
| Emergency access accounts | Separately governed emergency access controls |

### 7.3 Privileged identity authentication standard

**Mandatory phishing-resistant MFA is the proposed baseline for privileged identities.**

This standard applies to Global Administrators, Privileged Role Administrators, Security Administrators and other roles with significant administrative authority, as well as users performing sensitive administrative activities.

The governance requirements are:

1. Require phishing-resistant MFA for privileged identities wherever supported by the relevant Microsoft Entra capabilities and target resources.
2. Apply the requirement to privileged access whether the role is permanently assigned or eligible for activation.
3. Require the defined authentication strength when users activate privileged roles through Privileged Identity Management (PIM), where supported.
4. Restrict weaker authentication methods for privileged access; any exception must be formally risk-assessed, approved, time-bound and monitored.
5. Monitor changes to privileged users' authentication methods and registration details.
6. Ensure recovery and replacement of lost authentication methods follow a controlled identity-verification process.
7. Report privileged identities that do not meet the required authentication standard as security exceptions.
8. Review the standard and its exceptions periodically.

FIDO2 security keys and appropriately configured passkeys are examples of phishing-resistant methods. Microsoft Authenticator number matching is stronger than simple push approval, but it is not classified as phishing-resistant MFA. SMS and voice OTP should not be the preferred methods for privileged identities.

### 7.4 MFA registration governance

The organisation should establish controls to ensure:

- Users register approved authentication methods.
- Privileged users meet stronger authentication requirements before receiving or activating privileged access.
- Changes to authentication methods are monitored.
- Lost or compromised authentication methods are promptly revoked.
- Authentication method registration and recovery processes are protected.
- Exceptions are documented and periodically reviewed.

## 8. Risk-Based Access Governance

Risk-based access decisions provide additional protection when identity or sign-in activity presents potential threats.

Where Microsoft Entra ID Protection capabilities and appropriate licensing are available, the organisation can use risk signals to strengthen access decisions.

### User risk

User risk relates to the likelihood that an identity has been compromised.

Proposed controls include:

- Require secure password change or remediation.
- Investigate suspected account compromise.
- Review authentication methods.
- Reassess privileged permissions.
- Escalate unresolved high-risk identities.

### Sign-in risk

Sign-in risk relates to the likelihood that a particular authentication attempt is not legitimate.

Proposed controls include:

- Require additional authentication.
- Apply stronger authentication requirements.
- Block high-risk sign-ins where appropriate.
- Investigate unusual authentication patterns.

Risk policies should be designed with consideration for false positives, business continuity and available remediation capabilities.

## 9. Policy Exceptions and Emergency Access

Conditional Access exclusions should be treated as controlled security exceptions, not permanent administrative conveniences.

Each exception should include:

- Business justification.
- Named business owner.
- Technical owner.
- Risk assessment.
- Compensating controls.
- Approval authority.
- Expiry date.
- Periodic review.
- Documented removal or renewal decision.

### Emergency access accounts

Emergency access accounts support recovery when normal administrative access is unavailable.

The proposed governance model includes:

- Dedicated emergency accounts.
- Strong protection of credentials and authentication methods.
- Restricted and documented use.
- Immediate alerting when an account is used.
- Periodic validation of account accessibility.
- Regular review of exclusions and permissions.

Emergency accounts should not become routine administrative accounts. Their authentication design should be separately assessed to preserve recoverability while maintaining strong protection and monitoring.

## 10. Policy Deployment and Control Validation

A controlled deployment approach reduces the risk of accidental business disruption.

### Proposed deployment stages

**Stage 1 – Assessment**

- Identify user populations and enterprise applications.
- Review existing authentication requirements.
- Identify legacy authentication dependencies.
- Identify emergency access requirements.
- Establish policy owners and approval responsibilities.

**Stage 2 – Policy Design**

- Define policy conditions and access requirements.
- Map policies to user and application populations.
- Identify approved exclusions.
- Define expected policy outcomes.
- Assess licensing and technical dependencies.

**Stage 3 – Controlled Validation**

- Use report-only mode where appropriate.
- Assess the impact on representative user groups.
- Validate expected policy outcomes.
- Identify legitimate business access that may be affected.
- Review exclusions and remediation requirements.

**Stage 4 – Controlled Enforcement**

- Obtain appropriate security and business approval.
- Introduce policies in controlled stages.
- Monitor sign-in outcomes.
- Resolve unintended access disruptions.
- Record approved exceptions.

**Stage 5 – Ongoing Governance**

- Review policy effectiveness.
- Monitor exceptions and policy changes.
- Assess authentication coverage.
- Review sign-in risk trends.
- Reassess policies when business or technology requirements change.

### Proposed control validation scenarios

| Scenario | Expected control outcome |
|---|---|
| Employee accesses Microsoft 365 | MFA requirement is evaluated |
| Administrator accesses privileged portal | Phishing-resistant authentication requirement is evaluated |
| Administrator activates an eligible privileged role | Required authentication strength and PIM activation controls are evaluated |
| User attempts legacy authentication | Access is blocked by the applicable policy |
| User accesses a restricted resource from a non-compliant device | Device-based restriction is enforced |
| High-risk sign-in is detected | Configured risk-based control is applied |
| Approved emergency account is used | Activity is monitored and escalated |
| Policy exception reaches expiry | Exception is reviewed and renewed or removed |

## 11. Management KPIs and KRIs

The following metrics support management oversight of authentication and Conditional Access governance.

### Key Performance Indicators (KPIs)

| KPI | Measurement | Proposed target |
|---|---|---|
| Workforce MFA coverage | Percentage of in-scope workforce identities protected by MFA | 100% |
| Privileged phishing-resistant MFA coverage | Percentage of in-scope privileged identities meeting the required authentication strength | 100% |
| Conditional Access policy coverage | Percentage of in-scope applications and user populations covered by approved policies | 100% |
| Policy review completion | Percentage of scheduled policy reviews completed | ≥98% |
| Exception review completion | Percentage of exceptions reviewed within the defined review period | 100% |

### Key Risk Indicators (KRIs)

| KRI | Risk measured | Proposed threshold |
|---|---|---|
| Workforce identities without MFA | Exposure to password-only authentication | 0 |
| Privileged identities without required phishing-resistant MFA | Increased privileged account compromise risk | 0 unapproved |
| Expired policy exceptions | Uncontrolled policy exclusions | 0 |
| Unapproved Conditional Access changes | Risk of unauthorised policy modification | 0 |
| High-risk sign-ins unresolved beyond SLA | Delayed response to identity threats | 0 |

Targets are proposed governance thresholds and should be calibrated against organisational risk appetite, technical feasibility and approved policy scope.

## 12. Roles and Responsibilities

| Role | Responsibility |
|---|---|
| IAM Governance | Defines access policy standards and governance requirements |
| Information Security | Owns security requirements and risk acceptance |
| Entra ID Administrator | Manages technical policy configuration |
| SOC / Security Operations | Monitors suspicious sign-ins and security alerts |
| Business Application Owner | Confirms application access requirements |
| Endpoint Management | Defines and manages device compliance requirements |
| HR / Identity Source Owner | Supports accurate workforce identity information |
| Internal Audit | Independently assesses control design and operating effectiveness |

Policy ownership, technical administration and risk acceptance should be appropriately separated.

## 13. Technology and Licensing Considerations

Microsoft Entra capabilities should be selected according to the organisation's subscription and technical requirements.

- Conditional Access generally requires Microsoft Entra ID P1 or a qualifying bundle.
- Risk-based Conditional Access using Microsoft Entra ID Protection requires the appropriate P2 capability.
- Authentication strengths and individual authentication methods have their own configuration and support requirements.
- Device compliance enforcement depends on appropriate device-management integration and device registration.
- Application coverage depends on application integration and the ability of the resource to participate in Conditional Access evaluation.
- Privileged Identity Management capabilities and authentication requirements depend on the applicable licensing, role configuration and supported resource.

Licensing and feature availability should be validated before finalising the production design.

## 14. Key Risks and Mitigation

| Risk | Potential impact | Proposed mitigation |
|---|---|---|
| Incorrect policy configuration | Legitimate users may lose access | Report-only validation and controlled deployment |
| Excessive policy exclusions | Security controls may be bypassed | Formal exception approval and expiry |
| Weak authentication methods | Increased account compromise exposure | Strong authentication standards |
| Privileged identities using non-phishing-resistant methods | Increased risk of privileged account compromise | Mandatory phishing-resistant MFA baseline and exception governance |
| Inadequate emergency access governance | Administrative recovery may fail or be misused | Dedicated emergency access controls and monitoring |
| Unreviewed policy changes | Security posture may deteriorate | Change management and periodic review |
| Incomplete application coverage | Inconsistent access protection | Application inventory and coverage assessment |
| Risk detection not remediated | Compromised identities may retain access | Defined investigation and remediation SLAs |

## 15. Strategic Value and Leadership Perspective

An effective Conditional Access and MFA governance framework is more than a technical security configuration. It establishes a consistent enterprise approach to identity-based access decisions.

From an IAM leadership perspective, the framework provides:

- Consistent authentication standards across the enterprise.
- Stronger, phishing-resistant protection for privileged identities.
- Risk-based access governance.
- Improved visibility of identity-related security exposure.
- Formal ownership and accountability for access policies.
- Measurable security performance through KPIs and KRIs.
- Reduced dependence on passwords as the primary security control.
- Better alignment between identity governance, security operations and business requirements.

The IAM function should own the governance framework, while technical administrators manage policy configuration and security teams oversee threat detection and response.

The result is a more controlled, measurable and risk-aware enterprise access environment.
