# NIST CSF template library: catalogue

The full list of templates in the **📦 NIST CSF template library** of Open Compliance Hub, with their document tier, type, format and NIST CSF 2.0 subcategory mapping.

**91 templates in 16 categories, all published, covering all 106 NIST CSF 2.0 subcategories.** 63 are Word documents and 28 are Excel workbooks (registers and workbooks, with drop-down lists and a guide sheet).

Each template is a starting point: replace the `[placeholders]` (organisation name, owners, versions, targets) with your own details, then adapt the content to your environment.

Back to the [README](../README.md#nist-csf-template-library).

## Document tiers

| Tier | Documents | Purpose | Audience | Templates |
|---|---|---|---|---|
| 1 | Policies & Strategy | Sets direction: strategy, appetite and policies | Board, executives, all personnel and auditors | 5 |
| 2 | Standards & Methodologies | Defines minimum requirements, criteria and methods | Security, IT and risk teams | 12 |
| 3 | Procedures & Plans | Defines how activities are carried out | IT operations, security operations, incident responders | 30 |
| 4 | Records, Registers & Forms | Provides evidence that outcomes are achieved | Assessors, auditors, management | 44 |

## Categories

| # | Category | Templates |
|---|---|---|
| GV.OC / GV.RM | [Context & Risk Management Strategy](#gvoc--gvrm--context--risk-management-strategy) | 8 |
| GV.RR / GV.PO | [Roles, Responsibilities & Policy](#gvrr--gvpo--roles-responsibilities--policy) | 6 |
| GV.OV | [Oversight](#gvov--oversight) | 3 |
| GV.SC | [Cybersecurity Supply Chain Risk Management](#gvsc--cybersecurity-supply-chain-risk-management) | 8 |
| ID.AM | [Asset Management](#idam--asset-management) | 7 |
| ID.RA | [Risk Assessment](#idra--risk-assessment) | 9 |
| ID.IM | [Improvement](#idim--improvement) | 4 |
| PR.AA | [Identity Management, Authentication & Access Control](#praa--identity-management-authentication--access-control) | 6 |
| PR.AT | [Awareness & Training](#prat--awareness--training) | 3 |
| PR.DS | [Data Security](#prds--data-security) | 4 |
| PR.PS | [Platform Security](#prps--platform-security) | 5 |
| PR.IR | [Technology Infrastructure Resilience](#prir--technology-infrastructure-resilience) | 3 |
| DE | [Detect: Monitoring & Adverse Event Analysis](#de--detect-monitoring--adverse-event-analysis) | 5 |
| RS | [Respond: Incident Management](#rs--respond-incident-management) | 9 |
| RC | [Recover: Recovery & Communication](#rc--recover-recovery--communication) | 4 |
| X | [Profiles, Tiers & Assessment](#x--profiles-tiers--assessment) | 7 |

## GV.OC / GV.RM · Context & Risk Management Strategy

Mission, stakeholders, legal requirements, dependencies, risk objectives, appetite and tolerance, and the risk method (GV.OC, GV.RM).

| ID | Template | Tier | Type | Format | NIST CSF 2.0 subcategories |
|---|---|---|---|---|---|
| `CSF-GOV-001` | Cybersecurity Risk Management Strategy | T1 | Policy | DOCX | GV.RM-01–GV.RM-07, GV.OC-01 |
| `CSF-GOV-002` | Organizational Context Analysis | T4 | Record | DOCX | GV.OC-01–GV.OC-02, GV.OC-04–GV.OC-05 |
| `CSF-GOV-003` | Legal, Regulatory and Contractual Requirements Register | T4 | Register | XLSX | GV.OC-03 |
| `CSF-GOV-004` | Business Impact Analysis | T4 | Report | DOCX | GV.OC-04–GV.OC-05, ID.AM-05 |
| `CSF-GOV-005` | Risk Appetite and Tolerance Statement | T2 | Statement | DOCX | GV.RM-02, GV.RM-04 |
| `CSF-GOV-006` | Cybersecurity Risk Assessment Methodology | T2 | Methodology | DOCX | GV.RM-06, ID.RA-04–ID.RA-05 |
| `CSF-GOV-007` | Enterprise Risk Integration Procedure | T3 | Procedure | DOCX | GV.RM-03, GV.RM-05, GV.SC-03 |
| `CSF-GOV-008` | Strategic Opportunities Register | T4 | Register | XLSX | GV.RM-07 |

## GV.RR / GV.PO · Roles, Responsibilities & Policy

Leadership accountability, roles, resources, HR practices and the cybersecurity policy (GV.RR, GV.PO).

| ID | Template | Tier | Type | Format | NIST CSF 2.0 subcategories |
|---|---|---|---|---|---|
| `CSF-GOV-101` | Cybersecurity Policy | T1 | Policy | DOCX | GV.PO-01–GV.PO-02, GV.RR-01 |
| `CSF-GOV-102` | Roles and Responsibilities Matrix (RACI) | T4 | Register | XLSX | GV.RR-02, GV.SC-02 |
| `CSF-GOV-103` | Cybersecurity Resource Plan | T3 | Plan | DOCX | GV.RR-03 |
| `CSF-GOV-104` | Personnel Security Procedure | T3 | Procedure | DOCX | GV.RR-04, PR.AA-02 |
| `CSF-GOV-105` | Policy Management Procedure | T3 | Procedure | DOCX | GV.PO-01–GV.PO-02 |
| `CSF-GOV-106` | Policy Register | T4 | Register | XLSX | GV.PO-01–GV.PO-02 |

## GV.OV · Oversight

Reviews of the strategy and of cybersecurity performance by leadership (GV.OV).

| ID | Template | Tier | Type | Format | NIST CSF 2.0 subcategories |
|---|---|---|---|---|---|
| `CSF-GOV-201` | Cybersecurity Metrics and Reporting Standard | T2 | Standard | DOCX | GV.OV-03, GV.OV-01 |
| `CSF-GOV-202` | Cybersecurity Performance Dashboard | T4 | Register | XLSX | GV.OV-03 |
| `CSF-GOV-203` | Strategy Review Minutes | T4 | Record | DOCX | GV.OV-01–GV.OV-02 |

## GV.SC · Cybersecurity Supply Chain Risk Management

The C-SCRM programme: supplier criticality, due diligence, contracts, monitoring, incidents and offboarding (GV.SC).

| ID | Template | Tier | Type | Format | NIST CSF 2.0 subcategories |
|---|---|---|---|---|---|
| `CSF-SCR-001` | Supply Chain Risk Management Policy and Strategy | T1 | Policy | DOCX | GV.SC-01, GV.SC-03, GV.SC-09 |
| `CSF-SCR-002` | Supplier Inventory and Criticality Register | T4 | Register | XLSX | GV.SC-04, ID.AM-04 |
| `CSF-SCR-003` | Supplier Due Diligence Questionnaire | T4 | Checklist | DOCX | GV.SC-06, ID.RA-10 |
| `CSF-SCR-004` | Supplier Contract Security Requirements | T4 | Checklist | DOCX | GV.SC-05, GV.SC-10 |
| `CSF-SCR-005` | Supplier Risk Assessment and Monitoring Record | T4 | Form | DOCX | GV.SC-07, GV.SC-09, DE.CM-06 |
| `CSF-SCR-006` | Supplier Roles and Responsibilities Agreement | T4 | Form | DOCX | GV.SC-02, GV.SC-08 |
| `CSF-SCR-007` | Supplier Offboarding Checklist | T4 | Checklist | DOCX | GV.SC-10 |
| `CSF-SCR-008` | Hardware and Software Acquisition Integrity Procedure | T3 | Procedure | DOCX | ID.RA-09, GV.SC-05 |

## ID.AM · Asset Management

Inventories of hardware, software, services, data and data flows, prioritisation and life-cycle management (ID.AM).

| ID | Template | Tier | Type | Format | NIST CSF 2.0 subcategories |
|---|---|---|---|---|---|
| `CSF-AST-001` | Asset Management Standard | T2 | Standard | DOCX | ID.AM-01–ID.AM-08 |
| `CSF-AST-002` | Hardware Inventory | T4 | Register | XLSX | ID.AM-01 |
| `CSF-AST-003` | Software, Services and Systems Inventory | T4 | Register | XLSX | ID.AM-02, ID.AM-04 |
| `CSF-AST-004` | Network and Data Flow Diagram | T2 | Diagram | DOCX | ID.AM-03 |
| `CSF-AST-005` | Data Inventory and Classification | T4 | Register | XLSX | ID.AM-07, ID.AM-05 |
| `CSF-AST-006` | Asset Classification and Prioritisation Procedure | T3 | Procedure | DOCX | ID.AM-05 |
| `CSF-AST-007` | Asset Life-cycle and Secure Disposal Procedure | T3 | Procedure | DOCX | ID.AM-08 |

## ID.RA · Risk Assessment

Vulnerabilities, threat intelligence, risk analysis and response, changes and exceptions, disclosures and supplier assessment (ID.RA).

| ID | Template | Tier | Type | Format | NIST CSF 2.0 subcategories |
|---|---|---|---|---|---|
| `CSF-RSK-001` | Vulnerability Management Procedure | T3 | Procedure | DOCX | ID.RA-01, ID.RA-08, PR.PS-02 |
| `CSF-RSK-002` | Vulnerability Register | T4 | Register | XLSX | ID.RA-01 |
| `CSF-RSK-003` | Threat Intelligence Procedure | T3 | Procedure | DOCX | ID.RA-02–ID.RA-03, DE.AE-07 |
| `CSF-RSK-004` | Threat Register | T4 | Register | XLSX | ID.RA-03 |
| `CSF-RSK-005` | Cybersecurity Risk Register | T4 | Register | XLSX | ID.RA-04–ID.RA-06 |
| `CSF-RSK-006` | Risk Response Plan | T3 | Plan | DOCX | ID.RA-06 |
| `CSF-RSK-007` | Change and Exception Management Procedure | T3 | Procedure | DOCX | ID.RA-07 |
| `CSF-RSK-008` | Exception Request Form | T4 | Form | DOCX | ID.RA-07 |
| `CSF-RSK-009` | Vulnerability Disclosure Policy | T1 | Policy | DOCX | ID.RA-08 |

## ID.IM · Improvement

Improvements from evaluations, tests, exercises and operations, and maintained cybersecurity plans (ID.IM).

| ID | Template | Tier | Type | Format | NIST CSF 2.0 subcategories |
|---|---|---|---|---|---|
| `CSF-IMP-001` | Continuous Improvement Procedure | T3 | Procedure | DOCX | ID.IM-01–ID.IM-03 |
| `CSF-IMP-002` | Improvement and Action Plan Register | T4 | Register | XLSX | ID.IM-01–ID.IM-03 |
| `CSF-IMP-003` | Lessons Learned Report | T4 | Report | DOCX | ID.IM-02–ID.IM-03 |
| `CSF-IMP-004` | Cybersecurity Plans Maintenance Schedule | T4 | Register | XLSX | ID.IM-04 |

## PR.AA · Identity Management, Authentication & Access Control

Identities, credentials, authentication, access permissions and physical access (PR.AA).

| ID | Template | Tier | Type | Format | NIST CSF 2.0 subcategories |
|---|---|---|---|---|---|
| `CSF-IAM-001` | Identity and Access Management Policy | T1 | Policy | DOCX | PR.AA-01–PR.AA-06 |
| `CSF-IAM-002` | Access Request and Revocation Procedure | T3 | Procedure | DOCX | PR.AA-01, PR.AA-05 |
| `CSF-IAM-003` | Authentication Standard | T2 | Standard | DOCX | PR.AA-03–PR.AA-04, PR.AA-02 |
| `CSF-IAM-004` | User Access Review Record | T4 | Register | XLSX | PR.AA-05 |
| `CSF-IAM-005` | Privileged Access Management Procedure | T3 | Procedure | DOCX | PR.AA-05, PR.AA-03 |
| `CSF-IAM-006` | Physical Access Control Procedure | T3 | Procedure | DOCX | PR.AA-06 |

## PR.AT · Awareness & Training

Awareness for all personnel and training for specialised roles (PR.AT).

| ID | Template | Tier | Type | Format | NIST CSF 2.0 subcategories |
|---|---|---|---|---|---|
| `CSF-AWT-001` | Security Awareness and Training Plan | T3 | Plan | DOCX | PR.AT-01–PR.AT-02 |
| `CSF-AWT-002` | Training Records | T4 | Register | XLSX | PR.AT-01–PR.AT-02 |
| `CSF-AWT-003` | Acceptable Use Standard | T2 | Standard | DOCX | PR.AT-01, GV.PO-01 |

## PR.DS · Data Security

Protection of data at rest, in transit and in use, and backups (PR.DS).

| ID | Template | Tier | Type | Format | NIST CSF 2.0 subcategories |
|---|---|---|---|---|---|
| `CSF-DAT-001` | Data Protection Standard | T2 | Standard | DOCX | PR.DS-01–PR.DS-10 |
| `CSF-DAT-002` | Cryptography and Key Management Procedure | T3 | Procedure | DOCX | PR.DS-01–PR.DS-02 |
| `CSF-DAT-003` | Backup and Restore Procedure | T3 | Procedure | DOCX | PR.DS-11, RC.RP-03 |
| `CSF-DAT-004` | Backup and Restore Test Log | T4 | Log | XLSX | PR.DS-11, RC.RP-03 |

## PR.PS · Platform Security

Configuration, software and hardware maintenance, logging, software restriction and secure development (PR.PS).

| ID | Template | Tier | Type | Format | NIST CSF 2.0 subcategories |
|---|---|---|---|---|---|
| `CSF-PLT-001` | Secure Configuration Standard | T2 | Standard | DOCX | PR.PS-01, PR.PS-05 |
| `CSF-PLT-002` | Patch and End-of-Life Management Procedure | T3 | Procedure | DOCX | PR.PS-02–PR.PS-03 |
| `CSF-PLT-003` | Logging Standard | T2 | Standard | DOCX | PR.PS-04, DE.AE-03 |
| `CSF-PLT-004` | Secure Software Development Procedure | T3 | Procedure | DOCX | PR.PS-06 |
| `CSF-PLT-005` | Software Allowlist Register | T4 | Register | XLSX | PR.PS-05 |

## PR.IR · Technology Infrastructure Resilience

Network protection, environmental threats, resilience and capacity (PR.IR).

| ID | Template | Tier | Type | Format | NIST CSF 2.0 subcategories |
|---|---|---|---|---|---|
| `CSF-INF-001` | Network Security Standard | T2 | Standard | DOCX | PR.IR-01 |
| `CSF-INF-002` | Resilience and Capacity Plan | T3 | Plan | DOCX | PR.IR-03–PR.IR-04 |
| `CSF-INF-003` | Environmental Protection Checklist | T4 | Checklist | DOCX | PR.IR-02 |

## DE · Detect: Monitoring & Adverse Event Analysis

Continuous monitoring and the analysis of adverse events through to incident declaration (DE.CM, DE.AE).

| ID | Template | Tier | Type | Format | NIST CSF 2.0 subcategories |
|---|---|---|---|---|---|
| `CSF-DET-001` | Security Monitoring Procedure | T3 | Procedure | DOCX | DE.CM-01–DE.CM-09 |
| `CSF-DET-002` | Monitoring Coverage Register | T4 | Register | XLSX | DE.CM-01–DE.CM-09, PR.PS-04 |
| `CSF-DET-003` | Adverse Event Analysis Procedure | T3 | Procedure | DOCX | DE.AE-02–DE.AE-08 |
| `CSF-DET-004` | Incident Declaration Criteria | T2 | Standard | DOCX | DE.AE-08, DE.AE-04 |
| `CSF-DET-005` | Alert Triage Log | T4 | Log | XLSX | DE.AE-02, DE.AE-06 |

## RS · Respond: Incident Management

Incident management, analysis, reporting and communication, and mitigation (RS.MA, RS.AN, RS.CO, RS.MI).

| ID | Template | Tier | Type | Format | NIST CSF 2.0 subcategories |
|---|---|---|---|---|---|
| `CSF-RSP-001` | Incident Response Plan | T3 | Plan | DOCX | RS.MA-01–RS.MA-05, RS.MI-01–RS.MI-02, ID.IM-04 |
| `CSF-RSP-002` | Incident Report Form | T4 | Form | DOCX | RS.MA-02–RS.MA-03 |
| `CSF-RSP-003` | Incident Escalation Matrix | T4 | Register | XLSX | RS.MA-04 |
| `CSF-RSP-004` | Incident Register | T4 | Register | XLSX | RS.MA-01–RS.MA-05, RS.AN-08 |
| `CSF-RSP-005` | Incident Investigation Report | T4 | Report | DOCX | RS.AN-03, RS.AN-08 |
| `CSF-RSP-006` | Evidence Handling and Chain of Custody Form | T4 | Form | DOCX | RS.AN-06–RS.AN-07 |
| `CSF-RSP-007` | Incident Notification Procedure | T3 | Procedure | DOCX | RS.CO-02–RS.CO-03 |
| `CSF-RSP-008` | Incident Communication Log | T4 | Log | XLSX | RS.CO-02–RS.CO-03 |
| `CSF-RSP-009` | Ransomware Response Playbook | T3 | Procedure | DOCX | RS.MI-01–RS.MI-02, RS.MA-01 |

## RC · Recover: Recovery & Communication

Execution of the recovery plan and recovery communication (RC.RP, RC.CO).

| ID | Template | Tier | Type | Format | NIST CSF 2.0 subcategories |
|---|---|---|---|---|---|
| `CSF-REC-001` | Incident Recovery Plan | T3 | Plan | DOCX | RC.RP-01–RC.RP-06 |
| `CSF-REC-002` | Recovery Checklist | T4 | Checklist | DOCX | RC.RP-02–RC.RP-03, RC.RP-05 |
| `CSF-REC-003` | Recovery Closure Report | T4 | Report | DOCX | RC.RP-04, RC.RP-06 |
| `CSF-REC-004` | Recovery Communication Plan | T3 | Plan | DOCX | RC.CO-03–RC.CO-04 |

## X · Profiles, Tiers & Assessment

Organizational Profiles, Tier assessment, the self-assessment of all 106 subcategories, the CSF 1.1 to 2.0 transition and the map to ISO/IEC 27001.

| ID | Template | Tier | Type | Format | NIST CSF 2.0 subcategories |
|---|---|---|---|---|---|
| `CSF-PRF-001` | Organizational Profile Workbook (Current and Target) | T4 | Register | XLSX | All 106 subcategories |
| `CSF-PRF-002` | Organizational Profile Procedure | T3 | Procedure | DOCX | GV.OC-01, GV.RM-01, GV.OV-02, ID.IM-01 |
| `CSF-PRF-003` | Implementation Tiers Assessment | T4 | Register | XLSX | Governance and management characteristics |
| `CSF-PRF-004` | CSF 2.0 Self-Assessment Workbook | T4 | Register | XLSX | All 106 subcategories |
| `CSF-PRF-005` | CSF 1.1 to 2.0 Transition Map | T4 | Register | XLSX | All subcategories with a CSF 1.1 predecessor |
| `CSF-PRF-006` | CSF 2.0 to ISO/IEC 27001:2022 Map (indicative) | T4 | Register | XLSX | All 106 subcategories |
| `CSF-PRF-007` | CSF Implementation Roadmap | T3 | Plan | DOCX | GV.RM-01, ID.IM-01 |
