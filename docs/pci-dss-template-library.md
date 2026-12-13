# PCI DSS template library: catalogue

The full list of templates in the **📦 PCI DSS template library** of Open Compliance Hub, with their document tier, type, format and PCI DSS v4.0.1 requirement mapping.

**112 templates in 18 categories, all published, covering all 280 PCI DSS v4.0.1 requirements.** 88 are Word documents and 24 are Excel workbooks (registers and logs, with drop-down lists and a guide sheet).

Each template is a starting point: replace the `[placeholders]` (organisation name, owners, versions, tools) with your own details, then adapt the content to your environment.

Back to the [README](../README.md#pci-dss-template-library).

## Document tiers

| Tier | Documents | Purpose | Audience | Templates |
|---|---|---|---|---|
| 1 | Policies | Defines what must be done and why | All personnel, management, assessors | 14 |
| 2 | Standards & Programme Documents | Defines minimum technical and programme requirements | IT and security teams, assessors | 22 |
| 3 | Procedures & Plans | Defines how to perform specific tasks | Operational staff, system administrators | 27 |
| 4 | Records, Registers & Forms | Provides evidence that requirements are met | QSAs / ISAs, compliance officers, management | 49 |

## Categories

| # | Category | Templates |
|---|---|---|
| 00 | [PCI DSS Programme, Scope & Governance](#00--pci-dss-programme-scope--governance) | 10 |
| 01 | [Req 1 · Network Security Controls](#01--req-1--network-security-controls) | 6 |
| 02 | [Req 2 · Secure Configurations](#02--req-2--secure-configurations) | 5 |
| 03 | [Req 3 · Stored Account Data](#03--req-3--stored-account-data) | 6 |
| 03.1 | [Req 3 · Cryptographic Key Management](#031--req-3--cryptographic-key-management) | 5 |
| 04 | [Req 4 · Encryption in Transit](#04--req-4--encryption-in-transit) | 3 |
| 05 | [Req 5 · Malware Protection](#05--req-5--malware-protection) | 4 |
| 06 | [Req 6 · Secure Systems & Software](#06--req-6--secure-systems--software) | 11 |
| 07 | [Req 7 · Access by Business Need to Know](#07--req-7--access-by-business-need-to-know) | 4 |
| 08 | [Req 8 · Identification & Authentication](#08--req-8--identification--authentication) | 7 |
| 09 | [Req 9 · Physical Security & POI Devices](#09--req-9--physical-security--poi-devices) | 8 |
| 10 | [Req 10 · Logging & Monitoring](#10--req-10--logging--monitoring) | 7 |
| 11 | [Req 11 · Security Testing](#11--req-11--security-testing) | 10 |
| 12 | [Req 12 · Policy, Risk & People](#12--req-12--policy-risk--people) | 8 |
| 12.1 | [Req 12 · Third-Party Service Providers](#121--req-12--third-party-service-providers) | 5 |
| 12.2 | [Req 12 · Incident Response](#122--req-12--incident-response) | 5 |
| A | [Appendices A1–A3](#a--appendices-a1a3) | 3 |
| V | [Validation & Reporting](#v--validation--reporting) | 5 |

## 00 · PCI DSS Programme, Scope & Governance

Start here: define and confirm the scope every year (12.5.2), keep the diagrams and inventory current, and give every requirement an owner. Service providers also need executive responsibility (12.4.1) and quarterly reviews (12.4.2).

| ID | Template | Tier | Type | Format | PCI DSS v4.0.1 |
|---|---|---|---|---|---|
| `PCI-PRG-001` | PCI DSS Compliance Programme Charter | T2 | Charter | DOCX | 12.4.1, 12.5.1–12.5.2 |
| `PCI-PRG-002` | PCI DSS Scope Definition and Confirmation Procedure | T3 | Procedure | DOCX | 12.5.2, 12.5.2.1, 12.5.3 |
| `PCI-PRG-003` | Annual Scope Confirmation Record | T4 | Record | DOCX | 12.5.2 |
| `PCI-PRG-004` | Cardholder Data-Flow Diagram | T2 | Diagram | DOCX | 1.2.4 |
| `PCI-PRG-005` | Network Diagram | T2 | Diagram | DOCX | 1.2.3 |
| `PCI-PRG-006` | System Component Inventory | T4 | Register | XLSX | 12.5.1 |
| `PCI-PRG-007` | PCI DSS Roles and Responsibilities Matrix | T4 | Register | XLSX | 1.1.2, 2.1.2, 3.1.2, 4.1.2, 5.1.2, 6.1.2, 7.1.2, 8.1.2, 9.1.2, 10.1.2, 11.1.2, 12.1.3 |
| `PCI-PRG-008` | PCI DSS Compliance Calendar | T4 | Register | XLSX | 12.4.1, 10.4.1, 11.3.1, 11.3.2, 11.4.1, 1.2.7, 7.2.4, 12.10.2 |
| `PCI-PRG-009` | Executive Responsibility Statement (Service Providers) | T2 | Statement | DOCX | 12.4.1 |
| `PCI-PRG-010` | Quarterly Operational Review Record (Service Providers) | T4 | Record | DOCX | 12.4.2, 12.4.2.1 |

## 01 · Req 1 · Network Security Controls

Covers firewalls, cloud security groups, router ACLs and Kubernetes network policies. Review NSC rule sets at least every six months (1.2.7) and keep business justification for every allowed service, protocol and port.

| ID | Template | Tier | Type | Format | PCI DSS v4.0.1 |
|---|---|---|---|---|---|
| `PCI-NSC-001` | Network Security Controls Policy | T1 | Policy | DOCX | 1.1.1–1.1.2 |
| `PCI-NSC-002` | Network Security Controls Configuration Standard | T2 | Standard | DOCX | 1.2.1–1.2.2, 1.2.5–1.2.6, 1.2.8, 1.3.1–1.3.3, 1.4.1–1.4.5, 1.5.1 |
| `PCI-NSC-003` | NSC Rule Set Review Procedure | T3 | Procedure | DOCX | 1.2.7 |
| `PCI-NSC-004` | Approved Services, Protocols and Ports Register | T4 | Register | XLSX | 1.2.5–1.2.6 |
| `PCI-NSC-005` | NSC Rule Review Record | T4 | Record | DOCX | 1.2.7 |
| `PCI-NSC-006` | Network Change Request Form | T4 | Form | DOCX | 1.2.2, 6.5.1 |

## 02 · Req 2 · Secure Configurations

One hardening standard per system component type, based on an industry source (CIS, vendor, NIST). Vendor default accounts are removed or changed before a system goes live.

| ID | Template | Tier | Type | Format | PCI DSS v4.0.1 |
|---|---|---|---|---|---|
| `PCI-CFG-001` | Secure Configuration Policy | T1 | Policy | DOCX | 2.1.1–2.1.2 |
| `PCI-CFG-002` | System Hardening Standard | T2 | Standard | DOCX | 2.2.1–2.2.7 |
| `PCI-CFG-003` | Vendor Default Accounts and Settings Procedure | T3 | Procedure | DOCX | 2.2.2, 2.3.1 |
| `PCI-CFG-004` | Configuration Baseline Deviation Register | T4 | Register | XLSX | 2.2.1 |
| `PCI-CFG-005` | Wireless Environment Security Standard | T2 | Standard | DOCX | 2.3.1–2.3.2, 1.3.3, 4.2.1.2 |

## 03 · Req 3 · Stored Account Data

Keep as little account data as possible for as short a time as possible. Sensitive authentication data is never kept after authorisation; PAN is masked when shown and unreadable wherever stored.

| ID | Template | Tier | Type | Format | PCI DSS v4.0.1 |
|---|---|---|---|---|---|
| `PCI-DAT-001` | Account Data Protection Policy | T1 | Policy | DOCX | 3.1.1–3.1.2, 3.2.1, 3.3.1, 3.4.1, 3.5.1 |
| `PCI-DAT-002` | Data Retention and Secure Disposal Procedure | T3 | Procedure | DOCX | 3.2.1, 9.4.6–9.4.7 |
| `PCI-DAT-003` | Account Data Inventory and Retention Register | T4 | Register | XLSX | 3.2.1, 12.5.2 |
| `PCI-DAT-004` | Sensitive Authentication Data Handling Procedure | T3 | Procedure | DOCX | 3.3.1, 3.3.1.1–3.3.1.3, 3.3.2–3.3.3 |
| `PCI-DAT-005` | PAN Masking and Protection Standard | T2 | Standard | DOCX | 3.4.1–3.4.2, 3.5.1, 3.5.1.1–3.5.1.3 |
| `PCI-DAT-006` | Quarterly Account Data Discovery Record | T4 | Record | DOCX | 3.2.1, 12.5.2, 12.10.7 |

## 03.1 · Req 3 · Cryptographic Key Management

Key management covers the whole lifecycle: generation, distribution, storage, cryptoperiod and rotation, retirement, split knowledge and dual control, and custodian acknowledgement.

| ID | Template | Tier | Type | Format | PCI DSS v4.0.1 |
|---|---|---|---|---|---|
| `PCI-KEY-001` | Cryptographic Key Management Policy | T1 | Policy | DOCX | 3.6.1, 3.6.1.1–3.6.1.4, 3.7.1–3.7.9 |
| `PCI-KEY-002` | Key Management Procedure | T3 | Procedure | DOCX | 3.6.1.2–3.6.1.4, 3.7.1–3.7.9 |
| `PCI-KEY-003` | Cryptographic Architecture Description (Service Providers) | T2 | Standard | DOCX | 3.6.1.1 |
| `PCI-KEY-004` | Key Custodian Acknowledgement Form | T4 | Form | DOCX | 3.7.8 |
| `PCI-KEY-005` | Key Management Log | T4 | Log | XLSX | 3.7.1, 3.7.4–3.7.6 |

## 04 · Req 4 · Encryption in Transit

Strong cryptography for PAN over open, public networks; an inventory of trusted keys and certificates (4.2.1.1); PAN is never sent by end-user messaging without protection.

| ID | Template | Tier | Type | Format | PCI DSS v4.0.1 |
|---|---|---|---|---|---|
| `PCI-TRN-001` | Encryption in Transit Policy | T1 | Policy | DOCX | 4.1.1–4.1.2, 4.2.1, 4.2.2 |
| `PCI-TRN-002` | Trusted Keys and Certificates Inventory | T4 | Register | XLSX | 4.2.1.1 |
| `PCI-TRN-003` | Secure Transmission Configuration Standard | T2 | Standard | DOCX | 4.2.1, 4.2.1.2, 12.3.3 |

## 05 · Req 5 · Malware Protection

Anti-malware on all systems commonly affected; periodic evaluation of systems considered not at risk (5.2.3); anti-phishing mechanisms (5.4.1).

| ID | Template | Tier | Type | Format | PCI DSS v4.0.1 |
|---|---|---|---|---|---|
| `PCI-MAL-001` | Anti-Malware Policy | T1 | Policy | DOCX | 5.1.1–5.1.2, 5.2.1, 5.4.1 |
| `PCI-MAL-002` | Anti-Malware Configuration Standard | T2 | Standard | DOCX | 5.2.2, 5.3.1–5.3.2, 5.3.2.1, 5.3.3–5.3.5 |
| `PCI-MAL-003` | Systems Not at Risk of Malware Evaluation | T4 | Record | DOCX | 5.2.3, 5.2.3.1 |
| `PCI-MAL-004` | Anti-Phishing Procedure | T3 | Procedure | DOCX | 5.4.1, 12.6.3.1 |

## 06 · Req 6 · Secure Systems & Software

Secure development, code review, vulnerability ranking, patching, change management and payment page script management (6.4.3), with public-facing web applications protected (6.4.2).

| ID | Template | Tier | Type | Format | PCI DSS v4.0.1 |
|---|---|---|---|---|---|
| `PCI-DEV-001` | Secure Systems and Software Policy | T1 | Policy | DOCX | 6.1.1–6.1.2, 6.2.1, 6.3.1, 6.5.1 |
| `PCI-DEV-002` | Secure Coding Standard | T2 | Standard | DOCX | 6.2.1, 6.2.4 |
| `PCI-DEV-003` | Code Review Procedure and Checklist | T3 | Procedure | DOCX | 6.2.3, 6.2.3.1 |
| `PCI-DEV-004` | Developer Secure Coding Training Record | T4 | Record | DOCX | 6.2.2 |
| `PCI-DEV-005` | Vulnerability Identification and Risk Ranking Procedure | T3 | Procedure | DOCX | 6.3.1, 6.3.3 |
| `PCI-DEV-006` | Bespoke and Custom Software and Third-Party Component Inventory | T4 | Register | XLSX | 6.3.2 |
| `PCI-DEV-007` | Change Management Procedure | T3 | Procedure | DOCX | 6.5.1–6.5.6 |
| `PCI-DEV-008` | Change Request Form | T4 | Form | DOCX | 6.5.1–6.5.2 |
| `PCI-DEV-009` | Payment Page Script Management Procedure | T3 | Procedure | DOCX | 6.4.3, 11.6.1 |
| `PCI-DEV-010` | Payment Page Scripts Inventory | T4 | Register | XLSX | 6.4.3 |
| `PCI-DEV-011` | Public-Facing Web Application Protection Standard | T2 | Standard | DOCX | 6.4.1–6.4.2 |

## 07 · Req 7 · Access by Business Need to Know

Access is based on job classification and least privilege, approved by authorised personnel, and reviewed at least every six months (7.2.4). Application and system accounts are reviewed too (7.2.5.1).

| ID | Template | Tier | Type | Format | PCI DSS v4.0.1 |
|---|---|---|---|---|---|
| `PCI-ACC-001` | Access Control Policy | T1 | Policy | DOCX | 7.1.1–7.1.2, 7.2.1–7.2.3, 7.2.6, 7.3.1–7.3.3 |
| `PCI-ACC-002` | Role-Based Access Matrix | T4 | Register | XLSX | 7.2.1–7.2.2 |
| `PCI-ACC-003` | User Access Review Procedure | T3 | Procedure | DOCX | 7.2.4, 7.2.5.1, 8.2.6 |
| `PCI-ACC-004` | User Access Review Record | T4 | Record | DOCX | 7.2.4 |

## 08 · Req 8 · Identification & Authentication

Unique IDs, MFA for all access into the CDE (8.4.2), strong passwords or passphrases, and management of system and application accounts (8.6).

| ID | Template | Tier | Type | Format | PCI DSS v4.0.1 |
|---|---|---|---|---|---|
| `PCI-IAM-001` | Identification and Authentication Policy | T1 | Policy | DOCX | 8.1.1–8.1.2, 8.2.1, 8.3.1, 8.4.1–8.4.3 |
| `PCI-IAM-002` | Password and Passphrase Standard | T2 | Standard | DOCX | 8.3.1–8.3.10, 8.3.10.1, 8.3.11 |
| `PCI-IAM-003` | Multi-Factor Authentication Standard | T2 | Standard | DOCX | 8.4.1–8.4.3, 8.5.1 |
| `PCI-IAM-004` | User Account Lifecycle Procedure | T3 | Procedure | DOCX | 8.2.4–8.2.6, 8.2.8, 8.3.4 |
| `PCI-IAM-005` | Third-Party Remote Access Procedure | T3 | Procedure | DOCX | 8.2.3, 8.2.7, 8.4.3, 12.8.1 |
| `PCI-IAM-006` | Shared and Generic Account Exception Form | T4 | Form | DOCX | 8.2.2 |
| `PCI-IAM-007` | System and Application Account Register | T4 | Register | XLSX | 8.6.1–8.6.3, 7.2.5 |

## 09 · Req 9 · Physical Security & POI Devices

Facility entry controls, visitor management, media handling and destruction, and POI device inventory, inspection and tamper training (9.5).

| ID | Template | Tier | Type | Format | PCI DSS v4.0.1 |
|---|---|---|---|---|---|
| `PCI-PHY-001` | Physical Security Policy | T1 | Policy | DOCX | 9.1.1–9.1.2, 9.2.1, 9.3.1, 9.4.1, 9.5.1 |
| `PCI-PHY-002` | Facility Access and Visitor Procedure | T3 | Procedure | DOCX | 9.2.1, 9.2.1.1, 9.2.2–9.2.4, 9.3.1, 9.3.1.1, 9.3.2–9.3.4 |
| `PCI-PHY-003` | Visitor Log | T4 | Log | XLSX | 9.3.4 |
| `PCI-PHY-004` | Media Handling and Destruction Procedure | T3 | Procedure | DOCX | 9.4.1, 9.4.1.1–9.4.1.2, 9.4.2–9.4.5, 9.4.5.1, 9.4.6–9.4.7 |
| `PCI-PHY-005` | Media Inventory and Destruction Record | T4 | Register | XLSX | 9.4.5, 9.4.5.1, 9.4.6–9.4.7 |
| `PCI-PHY-006` | POI Device Inventory | T4 | Register | XLSX | 9.5.1.1 |
| `PCI-PHY-007` | POI Device Inspection Checklist | T4 | Checklist | DOCX | 9.5.1.2, 9.5.1.2.1 |
| `PCI-PHY-008` | POI Tamper Awareness Training Record | T4 | Record | DOCX | 9.5.1.3 |

## 10 · Req 10 · Logging & Monitoring

Audit logs on all system components, automated log review (10.4.1.1), synchronised time, retention for 12 months (3 months online), and a response to failures of critical security controls (10.7).

| ID | Template | Tier | Type | Format | PCI DSS v4.0.1 |
|---|---|---|---|---|---|
| `PCI-LOG-001` | Logging and Monitoring Policy | T1 | Policy | DOCX | 10.1.1–10.1.2, 10.2.1, 10.4.1, 10.5.1, 10.7.1 |
| `PCI-LOG-002` | Audit Log Configuration Standard | T2 | Standard | DOCX | 10.2.1, 10.2.1.1–10.2.1.7, 10.2.2, 10.3.1–10.3.4 |
| `PCI-LOG-003` | Log Review Procedure | T3 | Procedure | DOCX | 10.4.1, 10.4.1.1, 10.4.2, 10.4.2.1, 10.4.3 |
| `PCI-LOG-004` | Log Review Record | T4 | Log | XLSX | 10.4.1, 10.4.2, 10.4.3 |
| `PCI-LOG-005` | Time Synchronisation Standard | T2 | Standard | DOCX | 10.6.1–10.6.3 |
| `PCI-LOG-006` | Critical Security Control Failure Response Procedure | T3 | Procedure | DOCX | 10.7.1–10.7.3 |
| `PCI-LOG-007` | Control Failure Log | T4 | Log | XLSX | 10.7.2–10.7.3 |

## 11 · Req 11 · Security Testing

Wireless detection, internal and ASV vulnerability scans every three months, annual penetration tests and segmentation tests, intrusion and change detection, and payment page tamper detection (11.6.1).

| ID | Template | Tier | Type | Format | PCI DSS v4.0.1 |
|---|---|---|---|---|---|
| `PCI-TST-001` | Security Testing Policy | T1 | Policy | DOCX | 11.1.1–11.1.2, 11.3.1, 11.3.2, 11.4.1 |
| `PCI-TST-002` | Wireless Access Point Detection Procedure | T3 | Procedure | DOCX | 11.2.1–11.2.2 |
| `PCI-TST-003` | Authorised Wireless Access Points Inventory | T4 | Register | XLSX | 11.2.2 |
| `PCI-TST-004` | Vulnerability Scanning Procedure | T3 | Procedure | DOCX | 11.3.1, 11.3.1.1–11.3.1.3, 11.3.2, 11.3.2.1 |
| `PCI-TST-005` | Quarterly Vulnerability Scan Tracker | T4 | Register | XLSX | 11.3.1, 11.3.1.3, 11.3.2, 11.3.2.1 |
| `PCI-TST-006` | Penetration Testing Methodology | T2 | Methodology | DOCX | 11.4.1–11.4.7 |
| `PCI-TST-007` | Penetration Test Remediation Tracker | T4 | Register | XLSX | 11.4.4 |
| `PCI-TST-008` | Segmentation Test Report Template | T4 | Report | DOCX | 11.4.5–11.4.6 |
| `PCI-TST-009` | Intrusion and Change Detection Standard | T2 | Standard | DOCX | 11.5.1, 11.5.1.1, 11.5.2 |
| `PCI-TST-010` | Payment Page Change and Tamper Detection Procedure | T3 | Procedure | DOCX | 11.6.1 |

## 12 · Req 12 · Policy, Risk & People

The overall information security policy, acceptable use, targeted risk analyses (12.3.1), technology reviews, security awareness and personnel screening.

| ID | Template | Tier | Type | Format | PCI DSS v4.0.1 |
|---|---|---|---|---|---|
| `PCI-ISP-001` | Information Security Policy | T1 | Policy | DOCX | 12.1.1–12.1.4 |
| `PCI-ISP-002` | Acceptable Use Policy for End-User Technologies | T1 | Policy | DOCX | 12.2.1 |
| `PCI-ISP-003` | Targeted Risk Analysis Template | T4 | Form | DOCX | 12.3.1–12.3.2 |
| `PCI-ISP-004` | Cryptographic Cipher Suites and Protocols Review | T4 | Record | DOCX | 12.3.3 |
| `PCI-ISP-005` | Hardware and Software Technologies Review | T4 | Record | DOCX | 12.3.4 |
| `PCI-ISP-006` | Security Awareness Programme | T3 | Plan | DOCX | 12.6.1–12.6.3, 12.6.3.1–12.6.3.2 |
| `PCI-ISP-007` | Security Awareness Acknowledgement Record | T4 | Record | DOCX | 12.6.3 |
| `PCI-ISP-008` | Personnel Screening Procedure | T3 | Procedure | DOCX | 12.7.1 |

## 12.1 · Req 12 · Third-Party Service Providers

Every TPSP that shares account data or could affect its security is listed, under written agreement, monitored at least once a year, and mapped to the requirements it manages (12.8).

| ID | Template | Tier | Type | Format | PCI DSS v4.0.1 |
|---|---|---|---|---|---|
| `PCI-TPS-001` | Third-Party Service Provider Management Procedure | T3 | Procedure | DOCX | 12.8.1–12.8.5 |
| `PCI-TPS-002` | TPSP Register and Responsibility Matrix | T4 | Register | XLSX | 12.8.1, 12.8.4–12.8.5 |
| `PCI-TPS-003` | TPSP Written Agreement Security Clauses | T2 | Standard | DOCX | 12.8.2, 12.9.1 |
| `PCI-TPS-004` | TPSP Due Diligence Checklist | T4 | Checklist | DOCX | 12.8.3 |
| `PCI-TPS-005` | Customer Responsibility Matrix (Service Providers) | T4 | Register | XLSX | 12.9.1–12.9.2 |

## 12.2 · Req 12 · Incident Response

An incident response plan ready to be activated, tested at least once a year (12.10.2), with personnel available 24/7 and a procedure for PAN found where it is not expected (12.10.7).

| ID | Template | Tier | Type | Format | PCI DSS v4.0.1 |
|---|---|---|---|---|---|
| `PCI-IRP-001` | Incident Response Plan | T3 | Plan | DOCX | 12.10.1–12.10.4, 12.10.4.1, 12.10.5–12.10.7 |
| `PCI-IRP-002` | Incident Response Test Record | T4 | Record | DOCX | 12.10.2, 12.10.6 |
| `PCI-IRP-003` | Incident Response Team Contact and Training Register | T4 | Register | XLSX | 12.10.3–12.10.4, 12.10.4.1 |
| `PCI-IRP-004` | Unexpected PAN Storage Response Procedure | T3 | Procedure | DOCX | 12.10.7 |
| `PCI-IRP-005` | Security Incident Report Form | T4 | Form | DOCX | 12.10.1, 12.10.5 |

## A · Appendices A1–A3

A1 applies to multi-tenant service providers, A2 to POI terminals still using SSL/early TLS, and A3 (Designated Entities Supplemental Validation) only when an acquirer or brand requires it.

| ID | Template | Tier | Type | Format | PCI DSS v4.0.1 |
|---|---|---|---|---|---|
| `PCI-APX-001` | Multi-Tenant Service Provider Controls Standard (Appendix A1) | T2 | Standard | DOCX | A1.1.1–A1.1.4, A1.2.1–A1.2.3 |
| `PCI-APX-002` | SSL/Early TLS POI Risk Mitigation Plan (Appendix A2) | T3 | Plan | DOCX | A2.1.1–A2.1.3 |
| `PCI-APX-003` | Designated Entities Supplemental Validation Programme (Appendix A3) | T2 | Charter | DOCX | A3.1.1–A3.1.4, A3.2.1–A3.2.2, A3.2.2.1, A3.2.3–A3.2.5, A3.2.5.1–A3.2.5.2, A3.2.6, A3.2.6.1, A3.3.1, A3.3.1.2, A3.3.2–A3.3.3, A3.4.1, A3.5.1 |

## V · Validation & Reporting

Prepare for the assessment: choose the SAQ or ROC, collect evidence, document compensating controls or the customized approach, and track the AOC and quarterly scan milestones.

| ID | Template | Tier | Type | Format | PCI DSS v4.0.1 |
|---|---|---|---|---|---|
| `PCI-VAL-001` | SAQ Selection Record | T4 | Record | DOCX | 12.5.2 |
| `PCI-VAL-002` | Evidence Request (PBC) List | T4 | Register | XLSX | 12.4.1 |
| `PCI-VAL-003` | Compensating Control Worksheet | T4 | Form | DOCX | 12.3.1 |
| `PCI-VAL-004` | Customized Approach Controls Matrix | T4 | Form | DOCX | 12.3.2 |
| `PCI-VAL-005` | Assessment Readiness and AOC Checklist | T4 | Checklist | DOCX | 12.4.1, 12.5.2 |

---

The requirement statements quoted inside the templates are the short statements of the BSD-3-Clause [ComplianceAsCode](https://github.com/ComplianceAsCode/content) PCI DSS v4.0.1 control file. All other wording is original. PCI DSS is a standard of the PCI Security Standards Council; this library is not affiliated with or endorsed by PCI SSC.
