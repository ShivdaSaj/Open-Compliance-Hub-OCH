# SOC 2 template library: catalogue

The full list of templates in the **📦 SOC 2 template library** of Open Compliance Hub, with their document tier, type, format and the SOC 2 Trust Services Criteria each one supports.

**132 templates in 17 categories, all published, covering all 61 Trust Services Criteria (CC1–CC9, A1, C1, PI1 and P1–P8).** 96 are Word documents and 36 are Excel workbooks (registers, logs and workbooks, with drop-down lists and a guide sheet).

Each template is a starting point: replace the `[placeholders]` (organisation name, system, owners, service auditor) with your own details and adapt the content to your system. The wording is the hub’s own and not AICPA material; your service auditor decides what evidence is enough. The Trust Services Criteria are © AICPA; SOC 2® is a registered trademark of the AICPA.

Back to the [README](../README.md#soc-2-template-library).

## Document tiers

| Tier | Documents | Purpose | Audience | Templates |
|---|---|---|---|---|
| 1 | Policies | Sets direction: the information security policy and topic policies behind the controls | Executives, board, all staff, the service auditor | 15 |
| 2 | Standards, Statements & Charters | Defines minimum requirements, the system description and statements for customers | Security, engineering, DevOps, legal | 20 |
| 3 | Procedures & Plans | Defines how controls are performed | Control owners and operators | 22 |
| 4 | Records, Registers & Forms | Evidence the service auditor samples over the period | Control owners, compliance team, the service auditor | 75 |

## Categories

| # | Category | Templates |
|---|---|---|
| 1 | [Governance and control environment](#governance-and-control-environment) | 13 |
| 2 | [Communication and information](#communication-and-information) | 7 |
| 3 | [Risk assessment](#risk-assessment) | 6 |
| 4 | [Monitoring and internal audit](#monitoring-and-internal-audit) | 4 |
| 5 | [Policies and control activities](#policies-and-control-activities) | 6 |
| 6 | [Logical access](#logical-access) | 13 |
| 7 | [Physical security and disposal](#physical-security-and-disposal) | 6 |
| 8 | [System operations](#system-operations) | 7 |
| 9 | [Incident management](#incident-management) | 6 |
| 10 | [Change management](#change-management) | 6 |
| 11 | [Vendors and business continuity](#vendors-and-business-continuity) | 8 |
| 12 | [Availability](#availability) | 8 |
| 13 | [Confidentiality](#confidentiality) | 5 |
| 14 | [Processing integrity](#processing-integrity) | 6 |
| 15 | [Privacy](#privacy) | 13 |
| 16 | [SOC 2 report and audit](#soc-2-report-and-audit) | 13 |
| 17 | [Programme and assessment](#programme-and-assessment) | 5 |

## Governance and control environment

Code of conduct, board oversight, organisation and authorities, competence, screening, training and accountability (CC1).

| ID | Template | Tier | Type | Format | Criteria |
|---|---|---|---|---|---|
| `SOC-GOV-001` | Information Security Policy | T1 | Policy | DOCX | All 33 common criteria |
| `SOC-GOV-002` | Code of Conduct | T1 | Policy | DOCX | CC1.1, CC1.5 |
| `SOC-GOV-003` | Code of Conduct Acknowledgement | T4 | Form | DOCX | CC1.1 |
| `SOC-GOV-004` | Board / Audit Committee Charter (Security Oversight) | T2 | Charter | DOCX | CC1.2 |
| `SOC-GOV-005` | Board Security Briefing Minutes | T4 | Form | DOCX | CC1.2, CC2.2, CC4.2 |
| `SOC-GOV-006` | Organisation Chart and Reporting Lines | T2 | Diagram | DOCX | CC1.3 |
| `SOC-GOV-007` | Roles and Responsibilities Matrix (RACI) | T4 | Register | XLSX | CC1.3, CC5.3 |
| `SOC-GOV-008` | Job Description Template with Security Responsibilities | T4 | Form | DOCX | CC1.3–CC1.5 |
| `SOC-GOV-009` | Background Check Procedure | T3 | Procedure | DOCX | CC1.4 |
| `SOC-GOV-010` | Security Awareness Training Programme | T3 | Plan | DOCX | CC1.4, CC2.2 |
| `SOC-GOV-011` | Training Completion Log | T4 | Log | XLSX | CC1.4, CC2.2 |
| `SOC-GOV-012` | Performance Review and Disciplinary Policy | T1 | Policy | DOCX | CC1.5 |
| `SOC-GOV-013` | Succession Plan for Key Roles | T3 | Plan | DOCX | CC1.4 |

## Communication and information

Information quality, data inventories, internal and external communication and reporting channels (CC2).

| ID | Template | Tier | Type | Format | Criteria |
|---|---|---|---|---|---|
| `SOC-COM-001` | Information Asset Inventory | T4 | Register | XLSX | CC2.1, CC6.1 |
| `SOC-COM-002` | Data Flow Diagram | T2 | Diagram | DOCX | CC2.1 |
| `SOC-COM-003` | Information Produced by the Entity (IPE) Validation Record | T4 | Record | DOCX | CC2.1, CC4.1 |
| `SOC-COM-004` | Internal Communication Plan | T3 | Plan | DOCX | CC2.2 |
| `SOC-COM-005` | Whistle-blowing and Concern Reporting Procedure | T3 | Procedure | DOCX | CC2.2, CC1.1 |
| `SOC-COM-006` | External Communication and Trust Page Content | T2 | Standard | DOCX | CC2.3 |
| `SOC-COM-007` | Customer Security Commitments Register | T4 | Register | XLSX | CC2.3, CC3.1 |

## Risk assessment

Objectives and commitments, risk assessment and register, fraud risk and assessing significant change (CC3).

| ID | Template | Tier | Type | Format | Criteria |
|---|---|---|---|---|---|
| `SOC-RSK-001` | Risk Management Policy and Methodology | T2 | Methodology | DOCX | CC3.1–CC3.4 |
| `SOC-RSK-002` | Risk Register | T4 | Register | XLSX | CC3.2–CC3.3, CC5.1, CC9.1 |
| `SOC-RSK-003` | Annual Risk Assessment Report | T4 | Report | DOCX | CC3.2, CC3.1 |
| `SOC-RSK-004` | Fraud Risk Assessment | T4 | Record | DOCX | CC3.3 |
| `SOC-RSK-005` | Significant Change Assessment | T4 | Form | DOCX | CC3.4 |
| `SOC-RSK-006` | Risk Acceptance Form | T4 | Form | DOCX | CC3.2 |

## Monitoring and internal audit

Ongoing and separate evaluations, internal audit, deficiencies and corrective actions (CC4).

| ID | Template | Tier | Type | Format | Criteria |
|---|---|---|---|---|---|
| `SOC-MON-001` | Internal Audit and Control Monitoring Plan | T3 | Plan | DOCX | CC4.1 |
| `SOC-MON-002` | Internal Audit Report | T4 | Report | DOCX | CC4.1–CC4.2 |
| `SOC-MON-003` | Control Deficiency and Corrective Action Log | T4 | Log | XLSX | CC4.2 |
| `SOC-MON-004` | Security Metrics Dashboard Definition | T2 | Standard | DOCX | CC4.1, CC2.1 |

## Policies and control activities

The information security policy set, policy management and segregation of duties (CC5).

| ID | Template | Tier | Type | Format | Criteria |
|---|---|---|---|---|---|
| `SOC-POL-001` | Policy Management Procedure | T3 | Procedure | DOCX | CC5.3 |
| `SOC-POL-002` | Policy Register | T4 | Register | XLSX | CC5.3 |
| `SOC-POL-003` | Acceptable Use Policy | T1 | Policy | DOCX | CC5.3, CC1.1, CC6.7 |
| `SOC-POL-004` | Segregation of Duties Matrix | T4 | Register | XLSX | CC5.1, CC6.3 |
| `SOC-POL-005` | Technology General Controls Standard | T2 | Standard | DOCX | CC5.2 |
| `SOC-POL-006` | Control Activity Selection Record | T4 | Record | DOCX | CC5.1–CC5.2 |

## Logical access

Access control, identity and authentication, provisioning and reviews, encryption and keys, network and endpoint protection (CC6.1–6.3, 6.6–6.8).

| ID | Template | Tier | Type | Format | Criteria |
|---|---|---|---|---|---|
| `SOC-ACC-001` | Access Control Policy | T1 | Policy | DOCX | CC6.1–CC6.3, CC6.6 |
| `SOC-ACC-002` | Authentication and Password Standard | T2 | Standard | DOCX | CC6.1, CC6.6 |
| `SOC-ACC-003` | User Access Provisioning and De-provisioning Procedure | T3 | Procedure | DOCX | CC6.2–CC6.3 |
| `SOC-ACC-004` | Access Request Form | T4 | Form | DOCX | CC6.2–CC6.3 |
| `SOC-ACC-005` | User Access Review Record | T4 | Register | XLSX | CC6.2–CC6.3 |
| `SOC-ACC-006` | Role and Permission Matrix | T4 | Register | XLSX | CC6.3 |
| `SOC-ACC-007` | Privileged Access Management Standard | T2 | Standard | DOCX | CC6.1, CC6.3 |
| `SOC-ACC-008` | Encryption and Key Management Standard | T2 | Standard | DOCX | CC6.1, CC6.7 |
| `SOC-ACC-009` | Network Security Standard | T2 | Standard | DOCX | CC6.1, CC6.6 |
| `SOC-ACC-010` | Firewall and Security Group Review Record | T4 | Record | DOCX | CC6.6 |
| `SOC-ACC-011` | Endpoint Security Standard | T2 | Standard | DOCX | CC6.7–CC6.8 |
| `SOC-ACC-012` | Malware Protection and Software Installation Procedure | T3 | Procedure | DOCX | CC6.8 |
| `SOC-ACC-013` | Data Transmission and Removable Media Standard | T2 | Standard | DOCX | CC6.7 |

## Physical security and disposal

Physical access to offices and data centres, visitors, and disposal of equipment and media (CC6.4, CC6.5).

| ID | Template | Tier | Type | Format | Criteria |
|---|---|---|---|---|---|
| `SOC-PHY-001` | Physical Security Policy | T1 | Policy | DOCX | CC6.4 |
| `SOC-PHY-002` | Physical Access Review Record | T4 | Record | DOCX | CC6.4 |
| `SOC-PHY-003` | Visitor Log | T4 | Log | XLSX | CC6.4 |
| `SOC-PHY-004` | Equipment and Media Disposal Procedure | T3 | Procedure | DOCX | CC6.5, C1.2 |
| `SOC-PHY-005` | Disposal Certificate Log | T4 | Log | XLSX | CC6.5 |
| `SOC-PHY-006` | Data Centre Provider Assurance Review | T4 | Checklist | DOCX | CC6.4, A1.2 |

## System operations

Configuration baselines, vulnerability management, penetration testing, logging and monitoring (CC7.1, CC7.2).

| ID | Template | Tier | Type | Format | Criteria |
|---|---|---|---|---|---|
| `SOC-OPS-001` | Vulnerability Management Policy | T1 | Policy | DOCX | CC7.1 |
| `SOC-OPS-002` | Vulnerability Remediation Tracker | T4 | Register | XLSX | CC7.1 |
| `SOC-OPS-003` | Penetration Test Scope and Remediation Report | T4 | Report | DOCX | CC7.1, CC4.1 |
| `SOC-OPS-004` | Configuration Baseline Standard | T2 | Standard | DOCX | CC7.1, CC8.1 |
| `SOC-OPS-005` | Logging and Monitoring Standard | T2 | Standard | DOCX | CC7.2 |
| `SOC-OPS-006` | Security Alert Review Log | T4 | Log | XLSX | CC7.2–CC7.3 |
| `SOC-OPS-007` | Monitoring Tool Health Check | T4 | Checklist | DOCX | CC7.2 |

## Incident management

Event triage, incident response, communication, recovery and lessons learned (CC7.3–CC7.5).

| ID | Template | Tier | Type | Format | Criteria |
|---|---|---|---|---|---|
| `SOC-INC-001` | Incident Response Policy | T1 | Policy | DOCX | CC7.3–CC7.5 |
| `SOC-INC-002` | Incident Response Plan | T3 | Plan | DOCX | CC7.4–CC7.5, P6.6 |
| `SOC-INC-003` | Incident Register | T4 | Register | XLSX | CC7.3–CC7.5 |
| `SOC-INC-004` | Post-Incident Review Report | T4 | Report | DOCX | CC7.5, CC7.4 |
| `SOC-INC-005` | Incident Response Tabletop Exercise Report | T4 | Report | DOCX | CC7.4–CC7.5 |
| `SOC-INC-006` | Customer Incident Notification Template | T4 | Form | DOCX | CC7.4, CC2.3, P6.6 |

## Change management

Change management, secure development, testing, deployment, emergency changes and patching (CC8.1).

| ID | Template | Tier | Type | Format | Criteria |
|---|---|---|---|---|---|
| `SOC-CHG-001` | Change Management Policy | T1 | Policy | DOCX | CC8.1 |
| `SOC-CHG-002` | Secure Software Development Life Cycle Standard | T2 | Standard | DOCX | CC8.1, CC7.1 |
| `SOC-CHG-003` | Change Request Form | T4 | Form | DOCX | CC8.1 |
| `SOC-CHG-004` | Change Log | T4 | Log | XLSX | CC8.1 |
| `SOC-CHG-005` | Emergency Change Procedure | T3 | Procedure | DOCX | CC8.1 |
| `SOC-CHG-006` | Patch Management Procedure | T3 | Procedure | DOCX | CC8.1, CC7.1 |

## Vendors and business continuity

Vendor risk management, due diligence, SOC report reviews and business disruption risk (CC9).

| ID | Template | Tier | Type | Format | Criteria |
|---|---|---|---|---|---|
| `SOC-VEN-001` | Vendor Risk Management Policy | T1 | Policy | DOCX | CC9.2, P6.4 |
| `SOC-VEN-002` | Vendor Inventory and Risk Tiering | T4 | Register | XLSX | CC9.2 |
| `SOC-VEN-003` | Vendor Security Questionnaire | T4 | Checklist | DOCX | CC9.2 |
| `SOC-VEN-004` | Vendor SOC Report Review | T4 | Form | DOCX | CC9.2, CC4.1 |
| `SOC-VEN-005` | Vendor Contract Security Clauses Checklist | T4 | Checklist | DOCX | CC9.2, P6.4–P6.5 |
| `SOC-VEN-006` | Vendor Offboarding Checklist | T4 | Checklist | DOCX | CC9.2 |
| `SOC-VEN-007` | Business Disruption Risk Assessment | T4 | Record | DOCX | CC9.1 |
| `SOC-VEN-008` | Business Continuity Plan | T3 | Plan | DOCX | CC9.1, A1.2–A1.3 |

## Availability

Capacity, backup, disaster recovery and recovery testing (A1).

| ID | Template | Tier | Type | Format | Criteria |
|---|---|---|---|---|---|
| `SOC-AVL-001` | Capacity Management Procedure | T3 | Procedure | DOCX | A1.1 |
| `SOC-AVL-002` | Capacity Review Record | T4 | Record | DOCX | A1.1 |
| `SOC-AVL-003` | Backup Policy | T1 | Policy | DOCX | A1.2 |
| `SOC-AVL-004` | Backup Monitoring Log | T4 | Log | XLSX | A1.2 |
| `SOC-AVL-005` | Disaster Recovery Plan | T3 | Plan | DOCX | A1.2–A1.3, CC7.5 |
| `SOC-AVL-006` | Disaster Recovery and Restore Test Report | T4 | Report | DOCX | A1.3 |
| `SOC-AVL-007` | Environmental Threat Assessment | T4 | Record | DOCX | A1.2 |
| `SOC-AVL-008` | Service Level and Uptime Report | T4 | Report | DOCX | A1.1, CC2.3 |

## Confidentiality

Classification, retention and disposal of confidential information (C1).

| ID | Template | Tier | Type | Format | Criteria |
|---|---|---|---|---|---|
| `SOC-CNF-001` | Data Classification and Handling Policy | T1 | Policy | DOCX | C1.1, CC2.1 |
| `SOC-CNF-002` | Data Retention Schedule | T4 | Register | XLSX | C1.1, P4.2 |
| `SOC-CNF-003` | Confidential Information Inventory | T4 | Register | XLSX | C1.1 |
| `SOC-CNF-004` | Customer Data Deletion Procedure | T3 | Procedure | DOCX | C1.2, P4.3 |
| `SOC-CNF-005` | Non-Disclosure Agreement Template | T4 | Form | DOCX | C1.1, CC9.2 |

## Processing integrity

Specifications, input, processing, output and storage controls (PI1).

| ID | Template | Tier | Type | Format | Criteria |
|---|---|---|---|---|---|
| `SOC-PIN-001` | Processing Integrity Policy | T1 | Policy | DOCX | PI1.1–PI1.5 |
| `SOC-PIN-002` | Processing Specifications and Data Dictionary | T2 | Standard | DOCX | PI1.1 |
| `SOC-PIN-003` | Input Validation and Reconciliation Procedure | T3 | Procedure | DOCX | PI1.2 |
| `SOC-PIN-004` | Processing Error and Exception Log | T4 | Log | XLSX | PI1.3, PI1.2 |
| `SOC-PIN-005` | Output Reconciliation Record | T4 | Record | DOCX | PI1.4 |
| `SOC-PIN-006` | Data Storage Integrity Check Record | T4 | Record | DOCX | PI1.5 |

## Privacy

Notice, consent, collection, use and retention, access and correction, disclosure, breach notification, quality and complaints (P1–P8).

| ID | Template | Tier | Type | Format | Criteria |
|---|---|---|---|---|---|
| `SOC-PRV-001` | Privacy Policy (Internal) | T1 | Policy | DOCX | All 18 privacy criteria |
| `SOC-PRV-002` | Privacy Notice | T2 | Statement | DOCX | P1.1, P3.1 |
| `SOC-PRV-003` | Consent Management Procedure | T3 | Procedure | DOCX | P2.1, P3.2 |
| `SOC-PRV-004` | Consent Record | T4 | Log | XLSX | P2.1, P3.2 |
| `SOC-PRV-005` | Personal Information Inventory | T4 | Register | XLSX | P3.1, P4.1, P6.7 |
| `SOC-PRV-006` | Data Subject Request Procedure | T3 | Procedure | DOCX | P5.1–P5.2, P6.7, P4.3 |
| `SOC-PRV-007` | Data Subject Request Log | T4 | Log | XLSX | P5.1–P5.2, P6.7 |
| `SOC-PRV-008` | Disclosure Log (Authorised and Unauthorised) | T4 | Log | XLSX | P6.2–P6.3, P6.1 |
| `SOC-PRV-009` | Privacy Breach Notification Procedure | T3 | Procedure | DOCX | P6.6, P6.5, P6.3 |
| `SOC-PRV-010` | Data Processing Agreement Checklist | T4 | Checklist | DOCX | P6.4–P6.5, P6.1 |
| `SOC-PRV-011` | Data Quality Review Record | T4 | Record | DOCX | P7.1 |
| `SOC-PRV-012` | Privacy Complaints and Disputes Log | T4 | Log | XLSX | P8.1 |
| `SOC-PRV-013` | Privacy Compliance Review Report | T4 | Report | DOCX | P8.1, P4.1–P4.2 |

## SOC 2 report and audit

Scoping, system description (DC 200), management's assertion, control matrix, evidence requests, Type 2 testing, exceptions, CUECs, subservice organisations and bridge letters.

| ID | Template | Tier | Type | Format | Criteria |
|---|---|---|---|---|---|
| `SOC-AUD-001` | SOC 2 Scoping Memo | T4 | Record | DOCX | CC3.1, CC2.3 |
| `SOC-AUD-002` | System Description (DC 200) | T1 | Manual | DOCX | All 33 common criteria |
| `SOC-AUD-003` | Management's Assertion (Draft) | T2 | Statement | DOCX | CC3.1, CC1.2 |
| `SOC-AUD-004` | SOC 2 Control Matrix | T4 | Register | XLSX | All 61 criteria |
| `SOC-AUD-005` | Evidence Request List (PBC) | T4 | Register | XLSX | CC4.1, CC2.1 |
| `SOC-AUD-006` | Type 2 Sample Testing Worksheet | T4 | Register | XLSX | CC4.1 |
| `SOC-AUD-007` | Exception and Management Response Log | T4 | Log | XLSX | CC4.2 |
| `SOC-AUD-008` | Complementary User Entity Controls (CUEC) List | T4 | Register | XLSX | CC2.3 |
| `SOC-AUD-009` | Subservice Organisations and CSOC Register | T4 | Register | XLSX | CC9.2 |
| `SOC-AUD-010` | Bridge (Gap) Letter Template | T2 | Statement | DOCX | CC2.3 |
| `SOC-AUD-011` | Service Auditor Selection Checklist | T4 | Checklist | DOCX | CC4.1 |
| `SOC-AUD-012` | SOC 2 Readiness Assessment Report | T4 | Report | DOCX | All 61 criteria |
| `SOC-AUD-013` | Management Representation Letter Checklist | T4 | Checklist | DOCX | CC1.2, CC3.1 |

## Programme and assessment

The readiness workbook and scoping workbook for all 61 criteria, the map to ISO/IEC 27001, NIST CSF and the GDPR, and the SOC 2 roadmap.

| ID | Template | Tier | Type | Format | Criteria |
|---|---|---|---|---|---|
| `SOC-X-001` | SOC 2 Readiness Workbook | T4 | Register | XLSX | All 61 criteria |
| `SOC-X-002` | Points of Focus Checklist | T4 | Register | XLSX | All 61 criteria |
| `SOC-X-003` | TSC to ISO/IEC 27001, NIST CSF and GDPR Map (indicative) | T4 | Register | XLSX | All 61 criteria |
| `SOC-X-004` | SOC 2 Roadmap | T3 | Plan | DOCX | CC3.1, CC4.1 |
| `SOC-X-005` | Criteria Scoping Workbook | T4 | Register | XLSX | All 61 criteria |
