# Module 03 – RBAC, Entitlement Management & Segregation of Duties

**Classification:** Architecture and Governance Design  
**Scenario:** Hypothetical enterprise banking environment  
**Technology alignment:** Microsoft Entra ID and SailPoint IdentityIQ

## 1. Executive Summary

This module presents an illustrative access governance model that connects business roles, application entitlements, access permissions and Segregation of Duties (SoD) controls. It demonstrates how an organisation can structure access around business responsibilities, assign accountable ownership and identify incompatible combinations of duties.

The model is designed to support consistent access decisions, least-privilege principles, risk management and auditability across banking applications.

## 2. Business Objectives

- Establish standardised business roles aligned with job responsibilities.
- Map business roles to approved application permissions.
- Define ownership and approval requirements for roles and entitlements.
- Identify excessive, inappropriate or conflicting access.
- Support periodic role and entitlement reviews.
- Improve visibility of access risk and remediation requirements.

## 3. Governance Model

The framework uses four related control disciplines:

- **Access Control Matrix (ACM):** Documents which business roles require access to which applications and permissions.
- **Role-Based Access Control (RBAC):** Groups access entitlements according to defined business responsibilities.
- **Entitlement Management:** Defines and governs individual permissions available within applications and systems.
- **Segregation of Duties (SoD):** Identifies incompatible combinations of responsibilities and establishes preventive or detective controls.

## 4. Role Design and Ownership

Each business role should have a defined purpose, accountable business owner, eligible population, associated applications, mapped entitlements, risk classification and review frequency.

Business owners validate the business requirement. Application owners validate the technical permissions. IAM governance maintains the role and entitlement model and coordinates periodic review.

## 5. Access Control Matrix

The Access Control Matrix maps business roles to application permissions. It provides a consolidated view of intended access and helps identify unnecessary or conflicting permissions.

The accompanying workbook contains six worksheets:

| Worksheet | Description |
|---|---|
| Read Me | Explains the workbook purpose, hypothetical scenario, permission values and governance principles. |
| Role Catalogue | Defines business roles, functions, responsibilities, owners, risk tiers and review frequencies. |
| Entitlement Register | Lists application permissions, business and technical owners, risk classifications and approval requirements. |
| Access Control Matrix | Maps each business role to applications and permitted access levels. |
| SoD Conflict Matrix | Identifies incompatible duties, associated risks and recommended controls. |
| Definitions | Explains key IAM terminology, access levels and governance fields. |

## 6. RBAC Lifecycle

The proposed role lifecycle includes:

1. **Request and design:** Identify the business need, define responsibilities and map required entitlements.
2. **Validation:** Confirm least-privilege requirements, ownership and potential SoD conflicts.
3. **Approval:** Obtain business, application and risk approvals as required.
4. **Assignment:** Assign access to eligible users through the organisation's approved provisioning process.
5. **Review:** Reassess role membership and entitlement appropriateness at defined intervals.
6. **Change and retirement:** Remove obsolete access, reassess role mappings and retire roles that are no longer required.

## 7. Entitlement Governance

Each entitlement should have a clear description, business purpose, business owner, technical owner, risk classification, approval requirement and review frequency. Sensitive and privileged permissions should receive enhanced approval and review.

## 8. Segregation of Duties

SoD controls reduce the risk of fraud, error and unauthorised activity by preventing or detecting incompatible responsibilities.

Illustrative conflicts include:

- Vendor creation and payment approval.
- Payment initiation and approval of the same transaction.
- Journal creation and approval of the same journal.
- User provisioning and approval of the same access request.
- Employee record maintenance and approval of related payroll changes.

Potential conflicts should be assessed in their business and application context before being classified as confirmed violations. Where separation is not operationally feasible, exceptions should be formally justified, approved, time-bound and supported by compensating controls.

## 9. Access Request and Approval

The proposed workflow is:

1. User or manager submits an access request with business justification.
2. Role eligibility and requested entitlements are validated.
3. SoD checks are performed.
4. Business and application approvals are obtained.
5. Additional security or risk approval is obtained where required.
6. Approved access is provisioned through the relevant process.
7. Access and approval records are retained according to policy.

Microsoft Entra ID groups and application roles can support access assignment. SailPoint IdentityIQ can support enterprise identity governance, access requests and certification across connected applications, subject to the capabilities and integrations configured in the target environment.

## 10. Exceptions and Compensating Controls

Each exception should record the affected user and entitlement, conflict description, business justification, risk assessment, approving authority, compensating controls, expiry date and remediation owner.

Examples of compensating controls include independent transaction review, enhanced activity monitoring and secondary approval. Exceptions should be periodically reassessed and escalated when overdue.

## 11. Management KPIs and KRIs

**Key Performance Indicators**

- Role coverage: percentage of in-scope users assigned approved business roles.
- Role certification completion: percentage of scheduled role reviews completed.
- Access approval compliance: percentage of assignments with required approvals.
- Role mapping coverage: percentage of in-scope entitlements mapped to approved roles.
- Access remediation SLA: percentage of identified access issues resolved within the agreed timeframe.

**Key Risk Indicators**

- Number of unresolved confirmed SoD violations.
- Number of expired SoD exceptions.
- Number of entitlements without accountable owners.
- Number of access assignments without required approvals.
- Number of users with access beyond approved role requirements.

Targets should be established according to organisational risk appetite, regulatory requirements and control maturity.

## 12. Control Validation and Audit

The governance model should be assessed through role-owner validation, entitlement mapping reviews, access-request sampling, SoD conflict analysis, exception reviews, periodic certification and remediation tracking. Records should demonstrate accountability, approval and timely resolution.

## 13. Strategic Value and Leadership Perspective

A mature RBAC and SoD framework moves access decisions from fragmented, application-specific practices towards a consistent enterprise governance model. It strengthens accountability, reduces excessive access, improves control visibility and supports audit readiness through defined ownership and measurable outcomes.

## 14. Supporting Artefacts

The following files provide the illustrative data supporting this module:

- [Access Control Matrix](./Access-Control-Matrix.csv)
- [Business Role Catalogue](./Role-Catalogue.csv)
- [Entitlement Register](./Entitlement-Register.csv)
- [SoD Conflict Matrix](./SoD-Conflict-Matrix.csv)
- [Field Definitions](./Definitions.csv)

The Excel workbook consolidates these schedules into a multi-worksheet management artefact.

**Portfolio note:** All roles, applications, permissions, conflict scenarios and sample mappings are hypothetical. They are presented as an illustrative governance design and do not represent production access assignments.
