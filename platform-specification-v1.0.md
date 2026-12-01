# FORUS DIGITAL SOVEREIGNTY ASSESSMENT PLATFORM

Technical Architecture and Functional Specification

Product: FORUS Digital Sovereignty Assessment Platform
Product owner: FORUS Digital Cooperative
Application type: Multi-tenant web application
Primary users: FORUS Global Administration, Country Partners, Cooperatives, Independent Assessors and Governance Reviewers
Document status: Development specification – Version 1.0

---

## PART 1 — PRODUCT PURPOSE AND STRATEGIC OBJECTIVE

### 1.1 Purpose

The FORUS Digital Sovereignty Assessment Platform will provide a standardised, evidence-based framework for assessing whether cooperatives, cooperative federations and country-level cooperative ecosystems genuinely own, control and govern their digital infrastructure.

The platform will measure the extent to which digital transformation strengthens cooperative independence rather than creating technological, financial, operational or institutional dependency.

It will enable FORUS to assess, monitor, benchmark and report on digital sovereignty across:

- Individual cooperatives.
- Cooperative federations.
- National cooperative ecosystems.
- Country licensing deployments.
- Digital infrastructure providers.
- Payment and identity systems.
- Technology transfer programmes.
- Cooperative development initiatives.

The platform must support independent verification and transparent assessment.

### 1.2 Strategic positioning

The platform should be positioned as a practical governance and assurance instrument for cooperative digital transformation.

Its central principle:

Digital transformation must transfer capability, ownership and control to cooperatives, not simply transfer their activities onto third-party technology platforms.

The assessment must distinguish between:

1. Digitisation: Moving existing processes onto digital systems.
2. Digitalisation: Improving operations through digital technology.
3. Digital sovereignty: Retaining meaningful ownership, control, governance, portability and resilience over the digital systems on which the organisation depends.

### 1.3 Core objectives

The application must:

1. Establish a measurable digital sovereignty baseline.
2. Identify technology and infrastructure dependencies.
3. Assess cooperative ownership and governance rights.
4. Verify technology transfer and operational independence.
5. Assess data, identity and financial sovereignty.
6. Evaluate cybersecurity and business continuity.
7. Track corrective actions and improvements.
8. Enable independent assessments and verification.
9. Provide country and global comparison dashboards.
10. Produce credible assessment reports and certification recommendations.

The platform must not automatically equate a high numerical score with genuine sovereignty.

---

## PART 2 — USERS, ROLES AND ACCESS CONTROL

### 2.1 User roles

The system must implement granular role-based access control combined with organisation-level and country-level permissions.

**A. FORUS Global Administrator**

Responsibilities:

- Manage the global platform.
- Create and manage countries.
- Register country licensing partners.
- Create assessment templates.
- Configure assessment criteria.
- Manage global users and permissions.
- View authorised country and cooperative dashboards.
- Monitor assessment progress.
- Manage platform-wide reporting.
- Review country-level performance.
- Manage assessment versions.

Restrictions:

- Administrative access must not automatically confer ownership of cooperative data.
- Changes to completed assessments must be recorded in the audit log.
- Administrative access to sensitive evidence must be restricted and logged.

**B. Country Partner Administrator**

Responsibilities:

- Manage the country deployment.
- Register cooperatives and federations.
- Invite authorised cooperative users.
- Monitor assessment progress.
- Assign assessors.
- Review country reports.
- Monitor remediation actions.
- Track technology transfer milestones.

Restrictions:

- Cannot access other countries' records.
- Cannot alter independent assessment findings.
- Cannot approve their own independent certification.
- Cannot change global assessment standards.

**C. Cooperative Administrator**

Responsibilities:

- Register the cooperative.
- Manage organisational information.
- Complete self-assessments.
- Upload supporting evidence.
- Assign responsible persons.
- Track corrective actions.
- View cooperative assessment results.
- Request independent verification.
- Export its own records.

Restrictions:

- Cannot access another cooperative's confidential information.
- Cannot change assessor findings.
- Cannot issue its own independent certification.

**D. Independent Assessor**

Responsibilities:

- Receive assessment assignments.
- Review submitted evidence.
- Conduct assessments.
- Request additional documentation.
- Record findings.
- Assign risk ratings.
- Identify non-conformities.
- Recommend corrective actions.
- Submit assessment reports.

Restrictions:

- Cannot modify the underlying assessment standards.
- Cannot alter submitted evidence.
- Cannot administer the organisation being assessed.
- Must declare conflicts of interest.
- Must not independently approve their own final certification decision.

**E. Independent Certifier / Certification Reviewer**

Responsibilities:

- Review completed assessments.
- Examine assessor findings.
- Verify compliance with assessment methodology.
- Review unresolved critical risks.
- Approve, reject or defer certification recommendations.
- Issue signed assessment outcomes.

The certification reviewer must be institutionally separated from the assessment subject and, where practicable, from the original assessor.

**F. Governance Observer**

Responsibilities:

- View authorised reports.
- Monitor governance indicators.
- Review assessment history.
- View approved country-level and cooperative-level performance.
- Download authorised reports.

Restrictions:

- Read-only access.
- No evidence modification.
- No assessment modification.

**G. Platform Security Administrator**

Responsibilities:

- Manage security configuration.
- Review system activity.
- Monitor access anomalies.
- Manage retention and backup policies.
- Investigate security incidents.

This role must be separate from assessment approval.

### 2.2 Access hierarchy

Implement the following organisational hierarchy:

Global FORUS
→ Country
→ Country Licensing Partner
→ Federation
→ Cooperative
→ Assessment

Independent assessors must be assignable to one or more assessments without receiving general access to the organisation's other confidential records.

Implement tenant isolation at the database and API levels, not merely by hiding information in the frontend.

---

## PART 3 — ASSESSMENT FRAMEWORK

### 3.1 Assessment structure

The assessment framework must contain ten primary domains.

Each domain must contain configurable assessment criteria, evidence requirements, scoring rules and risk classifications.

**Domain 1: Cooperative Ownership and Governance**

Assess:

- Legal ownership of digital infrastructure.
- Ownership of software and intellectual property.
- Cooperative governance over digital assets.
- Member participation in technology decisions.
- Member control over platform policies.
- Contractual rights and obligations.
- Vendor dependency.
- Exit and migration rights.

Key question:

Does the cooperative retain meaningful legal and operational control over its digital infrastructure?

**Domain 2: Technology Transfer and Ownership**

Assess:

- Access to source code where contractually applicable.
- Software licensing rights.
- Documentation availability.
- Technical training.
- Local technical capacity.
- Administrator access.
- System configuration rights.
- Maintenance independence.
- Knowledge transfer.
- Ability to operate or transition the system independently.

Key question:

Can the cooperative operate, maintain, adapt or transition its digital infrastructure without unreasonable dependence on an external provider?

**Domain 3: Data Sovereignty and Digital Identity**

Assess:

- Data ownership and stewardship arrangements.
- Data access rights.
- Data portability.
- Data location and jurisdiction.
- Identity governance.
- Credential control.
- Consent management.
- Privacy protection.
- Interoperability.
- Data deletion and retention policies.

Key question:

Can the cooperative control how its organisational and member data is collected, accessed, transferred and used?

**Domain 4: Financial Sovereignty and Payment Independence**

Assess:

- Access to payment infrastructure.
- Settlement dependencies.
- Payment interoperability.
- Financial data ownership.
- Custody arrangements.
- Transaction transparency.
- Alternative payment routes.
- Cross-border payment capabilities.
- Fees and economic dependency.
- Business continuity during payment provider outages.

Key question:

Can the cooperative participate in the digital economy without becoming dependent on a single payment provider or financial intermediary?

**Domain 5: Cybersecurity and Operational Resilience**

Assess:

- Security policies.
- Identity and access management.
- Encryption.
- Security monitoring.
- Incident response.
- Disaster recovery.
- Backup arrangements.
- Vulnerability management.
- Independent security testing.
- Recovery time and recovery point objectives.

Key question:

Can the cooperative protect and recover its digital operations when systems are attacked, disrupted or unavailable?

**Domain 6: Federated Architecture and Interoperability**

Assess:

- Open standards.
- API availability.
- Data exchange capabilities.
- System integration.
- Interoperability with other cooperatives.
- Cross-border interoperability.
- Decentralised governance.
- System portability.
- Avoidance of unnecessary vendor lock-in.

Key question:

Can the cooperative participate in a connected ecosystem without surrendering its institutional independence?

**Domain 7: Offline-First Capability and Business Continuity**

Assess:

- Offline transaction capability.
- Local data availability.
- Synchronisation mechanisms.
- Manual fallback procedures.
- Alternative communication channels.
- Recovery procedures.
- Continuity during internet outages.
- Continuity during cloud provider outages.
- Local operational capacity.

Key question:

Can essential cooperative activities continue when internet connectivity or external digital services fail?

**Domain 8: Economic Sustainability and Fair Access**

Assess:

- Total cost of ownership.
- Transparent pricing.
- Member affordability.
- Revenue sustainability.
- Fair distribution of economic benefits.
- Cooperative participation in value creation.
- Digital inclusion.
- Financial accessibility.
- Dependence on external subsidies.
- Long-term operational funding.

Key question:

Does digital infrastructure create sustainable economic value for the cooperative and its members?

**Domain 9: Country Licensing and Technology Transfer**

Assess:

- Local licensing arrangements.
- Local governance participation.
- Technology transfer commitments.
- Local technical training.
- Local support capabilities.
- Regulatory compliance.
- Country-level data governance.
- Local economic participation.
- Institutional partnerships.
- Long-term national operational capability.

Key question:

Does the country deployment create local capability and institutional ownership rather than simply distributing a foreign technology product?

**Domain 10: AI, Automation and Future Technology**

Assess:

- AI governance.
- Automated decision transparency.
- Human oversight.
- Algorithmic accountability.
- AI data governance.
- Model dependency.
- Explainability.
- Model portability where feasible.
- Intellectual property arrangements.
- Future technology adaptability.

Key question:

Can the cooperative adopt advanced technologies without losing control over its data, decisions, governance or institutional interests?

---

## PART 4 — FIVE NON-NEGOTIABLE SOVEREIGNTY TESTS

These five tests are mandatory and must operate as independent assessment gates.

A high aggregate score must never override failure of a critical sovereignty requirement.

**Test 1: Ownership**

Does the cooperative have clearly documented ownership, governance or enforceable rights over the digital assets and services essential to its operations?

**Test 2: Control**

Does the cooperative retain meaningful control over its data, users, permissions, operational decisions and essential infrastructure?

**Test 3: Portability**

Can the cooperative retrieve its data in usable formats and transition to alternative providers without unreasonable restrictions?

**Test 4: Resilience**

Can essential operations continue or recover within defined limits when a critical provider, system or network fails?

**Test 5: Interoperability**

Can the cooperative connect to other systems using documented interfaces and recognised standards without unacceptable dependency on a single provider?

Each test must support:

- Pass.
- Partial.
- Fail.
- Not assessed.
- Not applicable, with documented justification.

A critical failure must trigger a high-risk flag and prevent an unconditional sovereignty certification recommendation.

---

## PART 5 — SCORING ENGINE

### 5.1 Two separate measurements

The application must calculate two distinct measures:

A. Digital Sovereignty Maturity Score

Measures the extent to which the cooperative demonstrates the required capabilities.

B. Digital Sovereignty Risk Rating

Measures exposure to dependency, loss of control, operational disruption and other sovereignty-related risks.

Do not combine these into one misleading score.

### 5.2 Control-level scoring

Use the following default scale:

| Assessment result | Score |
|---|---|
| Pass | 100 |
| Partial | 50 |
| Fail | 0 |
| Not assessed | Excluded from completed-control denominator, but lowers coverage |
| Not applicable | Excluded only with reviewer-approved justification |

Evidence must be assessed separately from the declared status.

A cooperative's self-declared Pass must not be treated as independently verified until evidence has been reviewed.

### 5.3 Domain scoring

Calculate each domain's weighted score:

Domain Score = Sum of (Control Score × Control Weight) ÷ Sum of Applicable Control Weights.

Use configurable control weights, with default equal weights.

Calculate assessment coverage separately:

Coverage = Assessed Applicable Controls ÷ Total Applicable Controls × 100.

Show both figures on every dashboard.

A domain with a score of 90% and only 20% evidence coverage must not appear equivalent to a fully assessed domain scoring 90%.

### 5.4 Overall maturity score

Calculate the overall maturity score using configurable domain weights.

Default to equal weighting across the ten domains until an approved methodology version defines otherwise.

The application must store the methodology version used for every assessment.

### 5.5 Critical gate rules

The five non-negotiable tests must override the aggregate maturity score.

Suggested outcome rules:

- Approved for certification recommendation: No critical gate failures, sufficient evidence coverage and all mandatory review steps completed.
- Conditional: Partial critical gate findings or significant remediable gaps.
- Not approved: One or more critical gate failures.
- Insufficient evidence: Evidence coverage below the configured minimum.
- Under assessment: Assessment is not yet completed.

A provisional 80% minimum evidence coverage may be configured for a full review, but it must be adjustable by methodology administrators and must not be represented as an established legal or international standard.

### 5.6 Risk ratings

Use four risk levels:

| Risk | Meaning |
|---|---|
| Low | Controls are effective and residual exposure is limited |
| Moderate | Some weaknesses exist and require monitoring |
| High | Material exposure requiring corrective action |
| Critical | Fundamental sovereignty or operational failure |

Risk ratings must consider:

- Likelihood.
- Impact.
- Dependency concentration.
- Evidence confidence.
- Existing mitigation.
- Potential consequences.

A critical risk must never be hidden by a high maturity score.

### 5.7 Assessment status

Every assessment must have a lifecycle status:

Draft → Submitted → Evidence Review → Independent Assessment → Corrective Action → Certification Review → Finalised.

The application must support reopening an assessment with an auditable reason.

---

## PART 6 — APPLICATION ARCHITECTURE

### 6.1 Recommended stack

Use the following architecture:

Frontend:

- Next.js.
- React.
- TypeScript.
- Tailwind CSS.
- Accessible component library.

Backend:

- Next.js server-side application or a separately deployed Node.js API.
- REST API initially.
- Background processing for reports and evidence workflows.

Database:

- PostgreSQL.
- Prisma ORM.
- Database migrations.

Authentication:

- Secure authentication provider.
- Role-based access control.
- Multi-factor authentication for privileged and assessor roles.

Evidence storage:

- S3-compatible object storage.
- Private buckets.
- Time-limited signed download URLs.
- File type and malware validation.

Reporting:

- PDF generation.
- Excel exports.
- CSV exports.

Deployment:

- Containerised application.
- Environment-based configuration.
- Automated deployment pipeline.
- Separate development, staging and production environments.

The architecture must be modular so that country deployments can use different approved hosting environments without changing the core assessment methodology.

### 6.2 Logical architecture

User Interface
↓
Authentication and Authorisation
↓
Application API
↓
Assessment Engine
↓
PostgreSQL Database
↓
Evidence Storage
↓
Reporting and Analytics

Additional services:

- Notification service.
- Audit log service.
- Risk calculation service.
- Reporting engine.
- Integration layer.
- Backup and recovery service.

### 6.3 Multi-tenancy

Implement organisation-based tenant isolation.

Every cooperative, country partner and assessment record must be associated with the correct organisational scope.

Use database-level access policies where supported, supplemented by server-side authorisation checks.

Never rely on frontend filtering alone.

### 6.4 Country-level architecture

Each country deployment must support:

- Country-specific cooperative registration.
- Local assessment administrators.
- Country-specific reporting.
- Local compliance fields.
- Approved hosting arrangements.
- Country-specific evidence access rules.
- Global reporting of authorised aggregated indicators.

The global FORUS platform must not automatically receive unrestricted access to all country evidence.

---

## PART 7 — DATABASE SCHEMA

Use PostgreSQL with Prisma ORM.

The following represents the minimum logical data model. Expand it during implementation.

### 7.1 Core tables

**users**

- id: UUID
- email
- full_name
- password_hash or external_auth_id
- status
- mfa_enabled
- created_at
- updated_at
- last_login_at

**organisations**

- id: UUID
- parent_organisation_id
- country_id
- organisation_name
- organisation_type
- registration_number
- legal_jurisdiction
- address
- status
- created_at
- updated_at

Organisation types:

- FORUS global
- Country partner
- Federation
- Cooperative
- Technology provider
- Independent assessment body

**countries**

- id: UUID
- country_name
- ISO country code
- regulatory notes
- deployment status
- hosting region
- country administrator

**organisation_memberships**

- id
- user_id
- organisation_id
- role_id
- access_scope
- created_at
- status

**roles**

- id
- role_name
- permissions_json

**assessment_templates**

- id
- template_name
- methodology_version
- description
- status
- effective_date
- approved_by
- created_at

**assessment_domains**

- id
- template_id
- domain_name
- description
- weight
- sequence_number

**assessment_controls**

- id
- domain_id
- control_code
- control_name
- description
- assessment_question
- evidence_requirements
- control_weight
- criticality
- mandatory
- active

**assessments**

- id
- organisation_id
- country_id
- template_id
- assessment_period
- assessment_status
- maturity_score
- evidence_coverage
- risk_rating
- certification_status
- assigned_assessor_id
- submitted_at
- finalised_at
- created_at
- updated_at

**control_responses**

- id
- assessment_id
- control_id
- response_status
- declared_score
- verified_score
- evidence_confidence
- assessor_notes
- cooperative_response
- responsible_user_id
- assessed_at
- reviewed_at

**sovereignty_gate_results**

- id
- assessment_id
- gate_type
- result
- criticality
- evidence_reference
- reviewer_id
- review_notes

Gate types:

- Ownership
- Control
- Portability
- Resilience
- Interoperability

**evidence_files**

- id
- assessment_id
- control_response_id
- uploaded_by
- file_name
- storage_key
- mime_type
- file_size
- checksum
- evidence_type
- verification_status
- uploaded_at
- verified_at
- retention_until

**corrective_actions**

- id
- assessment_id
- control_response_id
- action_description
- priority
- responsible_user_id
- due_date
- status
- completion_evidence_id
- verified_by
- created_at
- completed_at

**assessor_assignments**

- id
- assessment_id
- assessor_user_id
- assigned_by
- assignment_date
- conflict_of_interest_status
- assignment_status

**certification_decisions**

- id
- assessment_id
- reviewer_id
- decision
- decision_date
- conditions
- expiry_date
- signature_reference
- report_reference

**audit_logs**

- id
- actor_user_id
- organisation_id
- action_type
- resource_type
- resource_id
- previous_value
- new_value
- timestamp
- IP or session reference where appropriate

**technology_transfer_milestones**

- id
- organisation_id
- country_id
- milestone_name
- description
- responsible_party
- target_date
- completion_date
- status
- evidence_id
- verification_status

**notifications**

- id
- recipient_user_id
- notification_type
- message
- resource_reference
- read_at
- created_at

**methodology_versions**

- id
- version_number
- change_description
- approved_by
- effective_date
- created_at

### 7.2 Database requirements

- UUID primary keys.
- Foreign key constraints.
- Created and updated timestamps.
- Soft deletion where legally and operationally appropriate.
- Immutable audit history.
- Versioned assessment templates.
- Tenant isolation.
- Database migrations.
- Backup and recovery procedures.
- No unrestricted access to evidence files.
- Retention and deletion controls.

---

## PART 8 — KEY USER WORKFLOWS

**Workflow 1: Register a country**

1. FORUS Global Administrator creates country record.
2. Country Licensing Partner is registered.
3. Country Administrator receives invitation.
4. Country deployment configuration is established.
5. Country partner registers federations and cooperatives.
6. Country dashboard becomes available.

**Workflow 2: Register a cooperative**

1. Cooperative submits registration.
2. Country administrator verifies its identity and legal details.
3. Cooperative administrator account is activated.
4. Organisation profile is completed.
5. Cooperative receives an assessment invitation.
6. Assessment template is assigned.

**Workflow 3: Cooperative self-assessment**

1. Cooperative administrator opens assessment.
2. System displays the ten assessment domains.
3. Each control is completed.
4. Cooperative uploads supporting evidence.
5. Responsible persons are assigned.
6. System calculates provisional maturity and coverage.
7. Outstanding items are highlighted.
8. Cooperative submits the assessment.

**Workflow 4: Independent assessment**

1. Country partner or FORUS administrator assigns an independent assessor.
2. Assessor accepts the assignment.
3. Conflict-of-interest declaration is completed.
4. Assessor reviews each control.
5. Evidence is accepted, rejected or marked insufficient.
6. Findings are recorded.
7. Risk ratings are assigned.
8. Corrective actions are issued.
9. Assessment is submitted for certification review.

**Workflow 5: Corrective action**

1. Finding is issued.
2. Responsible person receives notification.
3. Corrective action and deadline are assigned.
4. Organisation submits remediation evidence.
5. Assessor reviews the evidence.
6. Finding is closed or remains outstanding.
7. Assessment score is recalculated where appropriate.
8. Audit history is preserved.

**Workflow 6: Certification review**

1. Independent reviewer receives completed assessment.
2. Reviewer examines evidence and assessment methodology.
3. Five sovereignty gate results are checked.
4. Outstanding critical risks are reviewed.
5. Reviewer approves, rejects or defers the recommendation.
6. Decision and reasons are recorded.
7. Signed report is generated.
8. Certificate or assessment outcome is issued if approved.

Certification must be explicitly defined as an assessment outcome under the FORUS methodology, not as regulatory accreditation or government endorsement.

**Workflow 7: Country dashboard**

Country administrator can view:

- Registered cooperatives.
- Assessment completion.
- Average maturity by domain.
- Evidence coverage.
- Critical and high-risk findings.
- Corrective actions.
- Technology transfer milestones.
- Independent assessment status.
- Country-level progress over time.

**Workflow 8: Global dashboard**

FORUS Global Administrator can view authorised consolidated indicators:

- Number of participating countries.
- Number of registered cooperatives.
- Number of completed assessments.
- Global domain maturity.
- Sovereignty gate failures.
- Country comparisons.
- Technology transfer progress.
- High-risk systemic dependencies.
- Corrective action completion rates.

Global dashboards must use aggregated data where access to individual evidence is not authorised.

---

## PART 9 — SECURITY, PRIVACY AND TRUST

Security is a foundational requirement.

### 9.1 Authentication

Implement:

- Secure authentication.
- Multi-factor authentication.
- Password hashing using an established modern algorithm if passwords are managed locally.
- Session expiration.
- Secure session cookies.
- Account recovery.
- Login throttling.
- Privileged account protection.

### 9.2 Authorisation

Implement:

- Role-based access control.
- Organisation-level access.
- Country-level access.
- Assessment-specific access.
- Independent assessor permissions.
- Read-only governance access.
- Explicit permission checks on every sensitive API operation.

### 9.3 Evidence protection

Evidence uploads must:

- Use private object storage.
- Validate file type and size.
- Reject executable files.
- Scan files for malware.
- Generate cryptographic checksums.
- Use signed, time-limited download links.
- Record access and modification events.
- Support controlled retention and deletion.

Do not expose evidence through public URLs.

### 9.4 Data privacy

The platform must:

- Collect only information necessary for assessment.
- Avoid unnecessary personal member data.
- Provide configurable retention periods.
- Support access and correction requests.
- Define data controller and processor responsibilities.
- Support country-specific privacy requirements.
- Provide clear consent and notice mechanisms where applicable.

Design for relevant legal requirements, including South Africa's POPIA and applicable country data protection laws. Legal review is required before production deployment.

### 9.5 Auditability

Record:

- Login and logout events.
- Permission changes.
- Assessment changes.
- Evidence uploads and downloads.
- Assessor findings.
- Corrective action changes.
- Certification decisions.
- Methodology changes.
- Administrative interventions.

Audit logs must be tamper-resistant and accessible only to authorised reviewers.

### 9.6 Infrastructure resilience

Implement:

- Encrypted backups.
- Tested restoration.
- Disaster recovery procedures.
- Monitoring and alerting.
- Dependency and vulnerability scanning.
- Security testing.
- Defined recovery time objectives.
- Defined recovery point objectives.
- Documented incident response.

### 9.7 AI security

AI may assist with:

- Evidence classification.
- Document summarisation.
- Identifying missing evidence.
- Drafting corrective action recommendations.
- Detecting inconsistent assessment responses.

AI must not independently:

- Certify a cooperative.
- Override an assessor.
- Change a critical gate result.
- Approve evidence as verified.
- Make consequential decisions without human review.

AI-generated findings must be labelled and traceable.

---

## PART 10 — DASHBOARDS AND REPORTING

### 10.1 Cooperative dashboard

Display:

- Overall maturity score.
- Evidence coverage.
- Ten domain scores.
- Five sovereignty gate results.
- Current risk rating.
- Outstanding corrective actions.
- Assessment status.
- Next review date.
- Technology transfer progress.

### 10.2 Country dashboard

Display:

- Cooperative participation.
- Assessment completion.
- Country maturity distribution.
- Domain-level performance.
- Critical risks.
- High-risk dependencies.
- Technology transfer performance.
- Remediation progress.

### 10.3 Global dashboard

Display:

- Country participation.
- Cooperative participation.
- Global assessment completion.
- Global maturity distribution.
- Critical sovereignty failures.
- Interoperability readiness.
- Technology transfer progress.
- Systemic dependency patterns.

### 10.4 Reports

Generate:

1. Cooperative Digital Sovereignty Assessment.
2. Country Digital Sovereignty Report.
3. Independent Assessment Report.
4. Corrective Action Report.
5. Technology Transfer Progress Report.
6. Global Cooperative Digital Sovereignty Report.
7. Assessment Evidence Register.
8. Certification Decision Report.

All reports must identify the methodology version, assessment date, assessor, evidence coverage and limitations.

---

## PART 11 — DEVELOPMENT PHASES

**Phase 1: Foundation**

Deliver:

- Application setup.
- Database schema.
- Authentication.
- Role-based access.
- Organisation hierarchy.
- Country registration.
- Cooperative registration.
- Audit logging.

**Phase 2: Assessment engine**

Deliver:

- Ten assessment domains.
- Configurable controls.
- Five sovereignty gates.
- Scoring methodology.
- Evidence management.
- Risk ratings.
- Assessment versioning.

**Phase 3: Independent verification**

Deliver:

- Assessor assignment.
- Conflict-of-interest declarations.
- Evidence verification.
- Assessment findings.
- Corrective actions.
- Certification review.

**Phase 4: Dashboards and reporting**

Deliver:

- Cooperative dashboard.
- Country dashboard.
- Global dashboard.
- Reports.
- PDF and Excel exports.
- Comparative analytics.

**Phase 5: Production readiness**

Deliver:

- Security review.
- Tenant isolation testing.
- Permission testing.
- Backup and restore testing.
- Performance testing.
- Accessibility review.
- Data protection review.
- Deployment documentation.

---

## PART 12 — ACCEPTANCE CRITERIA

The first production release is not complete until the following conditions are met:

1. A FORUS administrator can create and configure a country.
2. A country partner can register cooperatives.
3. A cooperative can complete an assessment.
4. Evidence can be uploaded and securely accessed.
5. Assessors can independently verify evidence.
6. Assessors can issue findings and corrective actions.
7. Critical sovereignty gate failures override the aggregate maturity score.
8. Certification decisions require authorised independent review.
9. Users cannot access unauthorised country or cooperative records.
10. Country dashboards show only authorised information.
11. Global dashboards aggregate authorised indicators.
12. Assessment history is auditable.
13. Reports can be generated and exported.
14. Assessment methodology versions are preserved.
15. Backup and restoration have been tested.

A demonstration with sample data is not sufficient evidence of production readiness.

---
