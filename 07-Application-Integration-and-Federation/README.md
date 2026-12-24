# Module 07 – Application Integration & Federation

**Classification:** Architecture and Governance Design  
**Primary Technology:** Microsoft Entra ID  
**Focus Areas:** Enterprise Applications | App Registrations | SSO | SAML | OAuth 2.0 | OpenID Connect | SCIM

## 1. Executive Summary

This module presents an enterprise application integration and federation governance model using Microsoft Entra ID as the central identity provider.

The proposed model establishes consistent standards for onboarding enterprise applications, configuring Single Sign-On (SSO), managing application identities and permissions, governing authentication and federation relationships, and maintaining application ownership throughout the application lifecycle.

The objective is to improve security, simplify access management, strengthen accountability, and reduce risks associated with unmanaged application integrations.

## 2. Business Scenario

A hypothetical financial services organisation operates a portfolio of cloud-based and internally hosted applications supporting Finance, HR, Operations, Customer Services, and Information Security.

Applications have been integrated independently over time, resulting in inconsistent authentication methods, duplicated user accounts, unclear application ownership, and limited oversight of application permissions.

The organisation intends to establish Microsoft Entra ID as its central identity provider and introduce a governed application integration framework.

## 3. Business Objectives

- Centralise authentication through Microsoft Entra ID wherever technically feasible.
- Standardise SSO integration and federation protocols.
- Establish clear ownership and accountability for every enterprise application.
- Govern application registrations, permissions, and consent.
- Strengthen credential and certificate lifecycle management.
- Integrate application access with joiner, mover, and leaver processes.
- Improve visibility of application access, risks, and compliance.

## 4. Scope

The proposed governance framework covers:

- Enterprise application onboarding.
- Application registrations and service principals.
- SAML-based federation.
- OAuth 2.0 and OpenID Connect.
- Single Sign-On.
- Automated user provisioning using SCIM where supported.
- Application permissions and consent.
- Certificates, client secrets, and credential expiry.
- Application ownership and periodic reviews.
- External application access and guest identity considerations.

## 5. Microsoft Entra Application Architecture

### 5.1 App Registrations

An app registration defines an application's identity and configuration in Microsoft Entra ID.

It may include:

- Application client ID.
- Supported account types.
- Redirect URIs.
- Authentication configuration.
- API permissions.
- Certificates and client secrets.
- Exposed APIs and scopes.

**Governance requirement:** App registrations must have an accountable business owner and technical owner, documented business purpose, approved permissions, and a defined credential lifecycle.

### 5.2 Enterprise Applications

Enterprise Applications represent the tenant-specific service principal and application instance used to manage access and configuration within the organisation.

They support controls such as:

- User and group assignment.
- SSO configuration.
- Provisioning configuration.
- Application access visibility.
- Conditional Access application targeting where supported.
- Application-specific sign-in and audit information.

**Governance requirement:** Application onboarding must include ownership, access assignment, authentication configuration, risk classification, and periodic review.

### 5.3 Relationship Between the Two

An app registration defines the application's identity and configuration. The corresponding enterprise application represents its service principal in the organisation's tenant.

This distinction is important because application configuration and tenant-level access governance are related but separate responsibilities.

## 6. Authentication and Federation Standards

| Protocol | Primary purpose | Typical use |
|---|---|---|
| SAML 2.0 | Authentication and federation | Enterprise browser-based SSO |
| OAuth 2.0 | Authorisation | Delegated or application access to APIs |
| OpenID Connect | Authentication layer built on OAuth 2.0 | Modern application sign-in |
| SCIM 2.0 | Identity provisioning | Automated user and group lifecycle management |

### 6.1 SAML 2.0

SAML enables federated authentication between Microsoft Entra ID and a service provider.

Key governance considerations:

- Validate the service provider's entity ID.
- Validate assertion consumer service URL.
- Protect signing certificates and monitor expiry.
- Confirm NameID and claims mappings.
- Restrict access to approved users and groups.
- Validate authentication and sign-in behaviour.

### 6.2 OAuth 2.0

OAuth 2.0 enables applications to obtain authorised access to protected resources.

Governance considerations:

- Approve API permissions based on business necessity.
- Distinguish delegated permissions from application permissions.
- Review high-privilege permissions.
- Restrict administrative consent.
- Monitor permission changes and application access.

### 6.3 OpenID Connect

OpenID Connect adds an authentication layer to OAuth 2.0.

Governance considerations:

- Validate issuer and audience.
- Configure approved redirect URIs.
- Protect token-related application configuration.
- Review authentication claims and scopes.
- Avoid unnecessary exposure of user attributes.

## 7. Proposed Application Onboarding Process

1. **Business request:** Business owner submits an application integration request.
2. **Application assessment:** Identify business purpose, data classification, user population, hosting model, and risk.
3. **Ownership assignment:** Record accountable business owner and technical owner.
4. **Protocol selection:** Select SAML, OIDC, or another supported integration approach based on application capability.
5. **Security assessment:** Review authentication, permissions, redirect URIs, credentials, and data exposure.
6. **Access design:** Define approved user groups, role assignments, and access approval requirements.
7. **Integration approval:** Obtain required business, application, and security approvals.
8. **Validation:** Confirm the proposed configuration meets authentication, access, and security requirements.
9. **Operational handover:** Record support ownership, monitoring responsibilities, and review frequency.
10. **Periodic governance:** Reassess application access, permissions, ownership, and integration health.

## 8. Application Access and Provisioning Governance

Application access should be aligned with the organisation's role-based access model.

Proposed controls include:

- Access assigned through approved groups wherever feasible.
- Business owner approval for application access.
- Privileged application roles subject to enhanced approval.
- Access changes triggered by job or department changes.
- Access revoked when employment or contractual relationships end.
- Periodic access certification by designated reviewers.
- Automated provisioning and deprovisioning using SCIM where supported.

SCIM provisioning must be monitored for failed, delayed, or incomplete account lifecycle operations.

## 9. Application Permissions and Consent Governance

Application permissions can introduce significant organisational risk, particularly where applications receive access to sensitive organisational data.

The proposed governance model includes:

- Central application permission inventory.
- Business justification for each requested permission.
- Least-privilege permission selection.
- Enhanced review of high-privilege API permissions.
- Controlled administrative consent.
- Review of delegated and application permissions.
- Periodic reassessment of unused or unnecessary permissions.
- Monitoring of permission grants and changes.

Application permissions should be assessed based on the data and resources they can access, not merely the application name or business purpose.

## 10. Certificate and Client Secret Lifecycle

Application credentials must be managed through a controlled lifecycle.

| Lifecycle stage | Governance control |
|---|---|
| Creation | Approved credential request and ownership |
| Storage | Secure storage and restricted access |
| Monitoring | Expiry tracking and alerting |
| Rotation | Defined renewal and rotation requirements |
| Revocation | Immediate action for compromised credentials |
| Retirement | Removal of obsolete credentials |

Long-lived client secrets should be avoided where more secure alternatives are supported.

Managed identities or certificate-based authentication may be preferable depending on the application architecture and available platform capabilities.

## 11. Application Ownership and Periodic Review

Each application should have:

- A business owner accountable for business justification.
- A technical owner accountable for configuration and operational security.
- A designated access reviewer.
- A documented application criticality and risk classification.
- A defined review frequency.

Reviews should cover:

- Continued business requirement.
- Active users and assigned groups.
- Privileged application roles.
- API permissions and consent grants.
- Application credentials and expiry.
- Unused or abandoned integrations.
- Ownership changes and unresolved exceptions.

## 12. Security Risks and Proposed Controls

| Risk | Proposed control |
|---|---|
| Unauthorised application access | Approved group assignments and access reviews |
| Excessive API permissions | Least-privilege permission assessment |
| Uncontrolled consent grants | Restricted administrative consent |
| Expired application credentials | Credential inventory and expiry monitoring |
| Unmanaged application ownership | Mandatory business and technical owners |
| Weak federation configuration | Standardised protocol and configuration validation |
| Incomplete user deprovisioning | SCIM monitoring and lifecycle reconciliation |
| Unused enterprise applications | Periodic application inventory review |
| Unapproved redirect URIs | Controlled registration and change approval |

## 13. Management KPIs and KRIs

### Key Performance Indicators

| KPI | Measurement |
|---|---|
| SSO adoption | Percentage of eligible applications using approved SSO |
| Application ownership coverage | Percentage of applications with assigned business and technical owners |
| Application access review completion | Percentage of scheduled reviews completed |
| Credential monitoring coverage | Percentage of application credentials monitored for expiry |
| Provisioning success rate | Percentage of provisioning operations completed successfully |
| Application onboarding compliance | Percentage of new integrations meeting onboarding requirements |

### Key Risk Indicators

| KRI | Risk indicator |
|---|---|
| Unowned applications | Active applications without accountable owners |
| Excessive API permissions | Applications with permissions exceeding approved requirements |
| Expired credentials | Active applications using expired credentials |
| High-risk consent grants | Unreviewed or unauthorised high-privilege permissions |
| Orphaned application identities | Applications or service principals without valid ownership |
| Provisioning failures | Unresolved provisioning or deprovisioning failures |

Targets should be established according to application criticality, organisational risk appetite, and regulatory obligations.

## 14. Governance and Accountability

| Stakeholder | Responsibility |
|---|---|
| IAM Governance | Integration standards, access governance, and control oversight |
| Application Owner | Business justification and application access approval |
| Technical Owner | Application configuration and credential management |
| Information Security | Security assessment and risk oversight |
| Business Manager | Validation of user access requirements |
| Application Support | Operational monitoring and incident escalation |
| Internal Audit | Independent assessment of control effectiveness |

## 15. Control Validation and Audit

The proposed control validation approach should assess whether:

- Application onboarding approvals are documented.
- Business and technical ownership is assigned.
- SSO configuration follows approved standards.
- API permissions have appropriate justification and approval.
- Application credentials are monitored and managed.
- Access assignments are reviewed periodically.
- Provisioning and deprovisioning processes operate effectively.
- Exceptions are approved, tracked, and closed within agreed timelines.

Audit records should provide traceability from the original business request through approval, configuration governance, access assignment, and periodic review.

## 16. Strategic Value and Leadership Perspective

A governed application integration framework provides a consistent approach to managing application identities, authentication, and access across the enterprise.

From an IAM leadership perspective, the key priorities are:

- Establishing a centralised and accountable application integration model.
- Reducing identity fragmentation and inconsistent authentication practices.
- Improving visibility of application permissions and ownership.
- Embedding access governance into application onboarding and lifecycle management.
- Strengthening oversight of application identities and non-human access.
- Providing management with measurable indicators of integration security and governance effectiveness.

The framework positions IAM as a business control function that supports secure digital transformation while maintaining accountability, operational efficiency, and regulatory assurance.
