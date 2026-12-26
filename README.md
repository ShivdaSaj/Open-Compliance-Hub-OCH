<div align="center">

<img src="docs/images/och-logo.webp" width="240" alt="The animated 3D OCH emblem from the live portal">

# Open Compliance Hub (OCH)

**Open-Source Compliance Toolkit**

*One place to map, measure and master every regulation, standard and framework your organisation answers to.*

<img src="docs/icons/globe.svg" width="16" height="16" alt=""> **Live portal:** [compliance.sajinshivdas.online](https://compliance.sajinshivdas.online)

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE) [![GitHub repo](https://img.shields.io/badge/GitHub-Open--Compliance--Hub--OCH-181717?logo=github)](https://github.com/ShivdaSaj/Open-Compliance-Hub-OCH)

![Animated walkthrough: landing page, grouping the library by discipline, jurisdiction and type, filters and the breadcrumb](docs/animations/landing.webp)

</div>

---

## Contents

1. [What is Open Compliance Hub?](#what-is-open-compliance-hub)
2. [Why Open Compliance Hub?](#why-open-compliance-hub)
3. [Quick start: how to use it](#quick-start-how-to-use-it)
4. [Feature overview](#feature-overview)
5. [Landing page and compliance library](#landing-page-and-compliance-library)
6. [Template library](#template-library)
7. [Framework tabs: the common layout](#framework-tabs-the-common-layout)
8. [Two modes: Live portal and My assessment](#two-modes-live-portal-and-my-assessment)
9. [UAE IA tab](#uae-ia-tab)
10. [UAE IA in My assessment mode](#uae-ia-in-my-assessment-mode)
   - [UAE IA Tools and template library](#uae-ia-tools-and-template-library)
11. [ISO/IEC 27001:2022 tab](#isoiec-270012022-tab)
12. [ISO 27001 in My assessment mode](#iso-27001-in-my-assessment-mode)
13. [ISMS Tools (ISO 27001)](#isms-tools-iso-27001)
14. [PCI DSS v4.0.1 tab](#pci-dss-v401-tab)
15. [PCI DSS Tools](#pci-dss-tools)
16. [ISO 9001:2015 tab (Quality Management System)](#iso-90012015-tab-quality-management-system)
17. [QMS Tools (ISO 9001)](#qms-tools-iso-9001)
   - [ISO 9001 template library](#iso-9001-template-library)
18. [ISO/IEC 42001:2023 tab (AI Management System)](#isoiec-420012023-tab-ai-management-system)
19. [AIMS Tools (ISO 42001)](#aims-tools-iso-42001)
   - [ISO 42001 template library](#iso-42001-template-library)
20. [NIST CSF 2.0 tab](#nist-csf-20-tab)
21. [CSF Tools (NIST CSF)](#csf-tools-nist-csf)
   - [NIST CSF template library](#nist-csf-template-library)
22. [GDPR tab](#gdpr-tab)
23. [GDPR Tools](#gdpr-tools)
   - [GDPR template library](#gdpr-template-library)
24. [UAE PDPL tab](#uae-pdpl-tab)
25. [UAE PDPL Tools](#uae-pdpl-tools)
   - [UAE PDPL template library](#uae-pdpl-template-library)
26. [ADHICS tab](#adhics-tab)
27. [ADHICS Tools](#adhics-tools)
   - [ADHICS template library](#adhics-template-library)
28. [SOC 2 tab](#soc-2-tab)
29. [SOC 2 Tools](#soc-2-tools)
   - [SOC 2 template library](#soc-2-template-library)
30. [HIPAA tab](#hipaa-tab)
31. [HIPAA Tools](#hipaa-tools)
   - [HIPAA template library](#hipaa-template-library)
32. [India DPDPA tab](#india-dpdpa-tab)
33. [DPDPA Tools](#dpdpa-tools)
   - [DPDPA template library](#dpdpa-template-library)
34. [Reports and exports](#reports-and-exports)
35. [Backup and restore of your assessment](#backup-and-restore-of-your-assessment)
36. [Coming-soon frameworks](#coming-soon-frameworks)
37. [Accessibility, mobile and responsive design](#accessibility-mobile-and-responsive-design)
38. [Privacy and security](#privacy-and-security)
39. [How the score is calculated](#how-the-score-is-calculated)
40. [Status values](#status-values)
41. [Credits, data sources and licences](#credits-data-sources-and-licences)
42. [Licence](#licence)
43. [Disclaimer](#disclaimer)

> The short looping animations in this README show how to use each feature, with a caption for every step. They are recorded on the current portal in night mode. Dashboards are shown in My assessment with **example data** for a fictional "Example Organisation", so they do not show any real organisation's compliance posture.

---

## What is Open Compliance Hub?

Open Compliance Hub is a web portal for tracking compliance with security regulations, standards and frameworks. Each framework has its own tab with:

- the full control library, searchable and filterable
- live dashboards that update in real time
- print-ready and Excel reports
- a private **My assessment** mode, where anyone can run their own self-assessment in their browser

Twelve frameworks are fully built today:

| Framework | Content |
|---|---|
| <img src="docs/icons/flag-ae.svg" width="16" height="16" alt=""> **UAE IA**: UAE Information Assurance Regulation (V1.1) | 15 families (M1–M6 management, T1–T9 technical), 66 categories, **188 controls** with sub-controls, guidance, expected evidence, priority (P1–P4), compliance category, applicability and SoA |
| <img src="docs/icons/globe.svg" width="16" height="16" alt=""> **ISO/IEC 27001:2022** | **30** ISMS clause requirements (clauses 4–10) and **93** Annex A controls in 4 themes, with ISO/IEC 27002:2022 attributes, the 2013 → 2022 transition map, a risk register and a full **ISMS Tools** suite |
| <img src="docs/icons/credit-card.svg" width="16" height="16" alt=""> **PCI DSS v4.0.1** | **280** requirements in Requirements 1–12 and Appendices A1–A3, flagged as new in v4.0 or carried over, by goal and by who they apply to, with a **PCI DSS Tools** suite: SAQ eligibility wizard, readiness checklist, requirement responses and assessment registers |
| <img src="docs/icons/trophy.svg" width="16" height="16" alt=""> **ISO 9001:2015** (with Amd 1:2024) | **65** quality management system requirements in clauses 4–10, with PDCA phase, quality management principles, documented-information attributes, clause 4.3 applicability, links to the matching ISO 27001 clauses and a full **QMS Tools** suite |
| <img src="docs/icons/bot.svg" width="16" height="16" alt=""> **ISO/IEC 42001:2023** | **32** AI management system requirements (clauses 4–10) and **38** Annex A AI controls, with AI life-cycle stage, Annex C AI objectives, NIST AI RMF function, AI role and indicative EU AI Act attributes, a Statement of Applicability, AI system impact assessment, links to ISO 27001 and ISO 9001, and a full **AIMS Tools** suite |
| <img src="docs/icons/landmark.svg" width="16" height="16" alt=""> **NIST CSF 2.0** | **106** subcategories in 22 categories and 6 functions (Govern, Identify, Protect, Detect, Respond, Recover), with NIST's outcome statements and implementation examples, Organizational Profile (current and target Tier), the CSF 1.1 → 2.0 transition map, links to ISO 27001 and a full **CSF Tools** suite |
| <img src="docs/icons/flag-eu.svg" width="16" height="16" alt=""> **GDPR** | **60** requirements of Regulation (EU) 2016/679 in 16 sections and 6 chapters (scope, principles, lawful bases, rights, controller and processor duties, security and breaches, DPIAs, the DPO, transfers, employment and research), each with the text of the article and a link to the official text, points to check, the Art. 83 fine tier, links to ISO 27001 and ISO 42001, and a full **GDPR Tools** suite with legal deadlines |
| <img src="docs/icons/lock-keyhole.svg" width="16" height="16" alt=""> **UAE PDPL** | **65** requirements of Federal Decree-Law No. 45 of 2021 on the Protection of Personal Data in 14 sections and 7 areas (scope, lawful processing and consent, controller and processor duties, rights, security and impact assessment, cross-border transfers, the UAE Data Office), each with the text of the article in English, points to check, a comparison with the GDPR, the status of the Executive Regulations, links to the GDPR and ISO 27001, and a full **UAE PDPL Tools** suite |
| <img src="docs/icons/hospital.svg" width="16" height="16" alt=""> **ADHICS V2** | **147** items of the Abu Dhabi Healthcare Information and Cyber Security Standard (Department of Health – Abu Dhabi): 16 Section A governance requirements and **131** Section B controls in 11 domains, each with the DoH control demands, a checklist, the control category (Basic, Transitional, Advanced, Service Provider), healthcare specifics, DoH's map to the UAE IA Regulation, links to the UAE PDPL and ISO 27001, and a full **ADHICS Tools** suite |
| <img src="docs/icons/circle-check.svg" width="16" height="16" alt=""> **SOC 2** | **61** AICPA Trust Services Criteria (2017, with the revised points of focus of 2022): the common criteria CC1–CC9 (Security) and the criteria for Availability, Confidentiality, Processing Integrity and Privacy, each with the criterion statement, **325** points of focus to consider, the COSO component and principle, a scoping wizard for the categories and the report type (Type 1 or Type 2), links to ISO 27001, NIST CSF and the GDPR, and a full **SOC 2 Tools** suite |
| <img src="docs/icons/stethoscope.svg" width="16" height="16" alt=""> **HIPAA** | **121** requirements of the HIPAA Privacy, Security and Breach Notification Rules (45 CFR Parts 160 and 164) under 46 standards, with the regulation text, the **2026 Privacy Rule** changes that apply from 19 July 2027, required and addressable Security Rule specifications, who each requirement applies to, an applicability wizard for covered entities and business associates, links to ISO 27001, NIST CSF and the GDPR, and a full **HIPAA Tools** suite |
| <img src="docs/icons/flag-in.svg" width="16" height="16" alt=""> **India DPDPA** | **72** requirements of the Digital Personal Data Protection Act, 2023 and the DPDP Rules, 2025 in 18 sections and 12 areas (scope and lawful grounds, notice and consent, rights and grievances, security safeguards, breaches, retention, processors and transfers, children, Significant Data Fiduciaries, the Board, Consent Managers), each with the Gazette text of the section and its rule, points to check, the penalty in the Schedule, when it comes into force (most duties from 13 May 2027), a comparison with the GDPR, an applicability and role wizard, links to the GDPR, UAE PDPL and ISO 27001, and a full **DPDPA Tools** suite |

All 12 frameworks above are live. A framework added later shows a **Soon** badge in the library until its content is published.

---

## Why Open Compliance Hub?

The landing page explains what sets the hub apart, below the compliance library.

![Animated walkthrough: the Why Open Compliance Hub section with live numbers, the twelve differentiators, the Modular by design explorer by discipline, jurisdiction, type and industry, a tile that filters the library to healthcare, and the How it works steps](docs/animations/why.webp)

**Live numbers.** Four counters are worked out from the library itself, so they grow as frameworks and templates are added:

- frameworks in the library
- disciplines
- jurisdictions
- templates you can download (1,696 today)

**What makes it different:**

| | Differentiator | What it means for you |
|---|---|---|
| <img src="docs/icons/puzzle.svg" width="16" height="16" alt=""> | **Modular framework packs** | Each regulation or standard is a self-contained pack with its own tab, controls, attributes, tools, templates and versions. A new pack does not touch the others. |
| <img src="docs/icons/folders.svg" width="16" height="16" alt=""> | **Organised your way** | Group the library by discipline, jurisdiction or type, filter it by industry, and [switch off](#choose-your-frameworks) the frameworks you do not need. |
| <img src="docs/icons/lock.svg" width="16" height="16" alt=""> | **Private by design** | [My assessment](#two-modes-live-portal-and-my-assessment) stays in your browser. No account, no upload and no tracking scripts; back it up as a file whenever you like. |
| <img src="docs/icons/chart-column.svg" width="16" height="16" alt=""> | **Live dashboards** | Scores, heatmaps and charts for every framework, built on its own attributes and updated the moment the published posture changes. |
| <img src="docs/icons/compass.svg" width="16" height="16" alt=""> | **Scoping wizards** | Answer a few questions to find what applies (PCI DSS SAQ, ADHICS control categories, SOC 2 trust services categories, HIPAA covered entity or business associate and more), then scope the controls in one click. |
| <img src="docs/icons/briefcase-business.svg" width="16" height="16" alt=""> | **Toolkits per framework** | Gap assessments, Statements of Applicability, registers and questionnaires, with legal and internal deadline clocks and an action plan. |
| <img src="docs/icons/package.svg" width="16" height="16" alt=""> | **Template library** | Over 1,000 ready-to-download policies, procedures, registers and forms in four document tiers, each mapped to the controls it supports ([Template library](#template-library)). |
| <img src="docs/icons/link.svg" width="16" height="16" alt=""> | **Connected frameworks** | Controls link across ISO 27001, NIST CSF, GDPR, UAE IA and more, so one piece of work counts towards several obligations. |
| <img src="docs/icons/scroll-text.svg" width="16" height="16" alt=""> | **Sourced and referenced** | Official text quoted with attribution, points to check, guidance and expected evidence, with links to the official sources. |
| <img src="docs/icons/files.svg" width="16" height="16" alt=""> | **Reports and exports** | Print-ready PDF reports, CSV and Excel exports, and Statements of Applicability built from your data ([Reports and exports](#reports-and-exports)). |
| <img src="docs/icons/life-buoy.svg" width="16" height="16" alt=""> | **Backup and restore** | Save your assessment as a file and restore it on any device, including in the original dashboards kept as versions. |
| <img src="docs/icons/git-fork.svg" width="16" height="16" alt=""> | **Open source** | The portal and every template are MIT-licensed. Use them, adapt them and run the hub yourself. |

### Modular by design

Every framework is a pack described along four dimensions. The **Modular by design** explorer shows a tab for each one. Each tile lists the frameworks it holds, as coloured chips, with a count:

| Dimension | Answers | Tiles today | A tile… |
|---|---|---|---|
| <img src="docs/icons/compass.svg" width="16" height="16" alt=""> **Discipline** | What it protects | Information Security & Cyber · Data Protection & Privacy · Payments & Financial Services · Cloud & Service Assurance · Sector-Specific Security · AI & Emerging Technology · Governance, Risk & Quality | opens the library grouped by discipline, at that group |
| <img src="docs/icons/earth.svg" width="16" height="16" alt=""> **Jurisdiction** | Where it applies | International · European Union · United Arab Emirates · United States | opens the library grouped by jurisdiction, at that group |
| <img src="docs/icons/scale.svg" width="16" height="16" alt=""> **Type** | How binding it is | Laws & Regulations · Certifiable Standards · Industry & Contractual · Attestation Reports · Frameworks & Guidance | opens the library grouped by type, at that group |
| <img src="docs/icons/factory.svg" width="16" height="16" alt=""> **Industry** | Who it is aimed at | Cloud & service providers · Critical infrastructure · Financial services · Government · Healthcare · Payments | filters the library to that industry: the frameworks aimed at it plus those for all sectors |

For example, the **Healthcare** tile shows ADHICS and HIPAA plus the seven frameworks that apply to all sectors. The **Attestation Reports** tile takes you to SOC 2. Tiles are built from the framework metadata, so a new framework appears in them without any extra work.

### How it works

| 1. <img src="docs/icons/library.svg" width="16" height="16" alt=""> Choose | 2. <img src="docs/icons/target.svg" width="16" height="16" alt=""> Scope | 3. <img src="docs/icons/pen-line.svg" width="16" height="16" alt=""> Assess | 4. <img src="docs/icons/briefcase-business.svg" width="16" height="16" alt=""> Operate | 5. <img src="docs/icons/files.svg" width="16" height="16" alt=""> Report |
|---|---|---|---|---|
| Pick the frameworks that apply from the library. | Run the wizard or the Statement of Applicability. | Answer the gap assessment in My assessment. | Keep registers, clocks and templates up to date. | Export reports and back up your work. |

---

## Quick start: how to use it

1. **Open the portal** and pick a framework from the [compliance library](#landing-page-and-compliance-library), or use the tabs at the top.
2. **Explore the live dashboard** and the [controls explorer](#controls-explorer) to see the published compliance posture.
3. **Switch to <img src="docs/icons/pencil.svg" width="16" height="16" alt=""> My assessment** to record your own organisation's status. Your data stays [in your browser only](#two-modes-live-portal-and-my-assessment).
4. **Update controls**, add [risks](#risk-register) and work through the framework's own **Tools** tab, such as the [ISMS Tools](#isms-tools-iso-27001) for ISO 27001 or the [PCI DSS Tools](#pci-dss-tools).
5. **Save snapshots** to track progress, then export [reports](#reports-and-exports) as PDF, Excel or CSV.
6. **Back up** your assessment as `.json` and [restore it](#backup-and-restore-of-your-assessment) any time, on any browser.

---

## Feature overview

| Area | Highlights |
|---|---|
| **Landing page** | Animated hero with a 3D OCH emblem on a paper-texture background, night and day modes, rotating framework names, animated stat cards, and a compliance library grouped by discipline, jurisdiction or type, with filters, search and tilt-on-hover cards |
| **Why OCH** | Live numbers, twelve differentiators, a **Modular by design** explorer by discipline, jurisdiction, type and industry whose tiles open the library grouped or filtered that way, and the five steps of how it works |
| **My frameworks** | Switch each framework on or off in the library; the counters, framework tabs and typed line follow only the frameworks you keep on. Your choice is saved in your browser |
| **Template library** | Every framework's templates on one page: discipline › framework › category › template tree, breadcrumbs, and search and filters (jurisdiction, tier, type, availability) across all frameworks, linked both ways with each framework's own template tool |
| **Framework tabs** | One tab per framework. Sub-tabs: Dashboard, Controls, Reports & tools, Overview; plus ISMS Tools, Risks and 2013 → 2022 for ISO 27001, PCI DSS Tools and Risks for PCI DSS, QMS Tools and Risks for ISO 9001, AIMS Tools and Risks for ISO 42001, CSF Tools, Risks and 1.1 → 2.0 for NIST CSF, GDPR Tools and Risks for GDPR, UAE PDPL Tools and Risks for UAE PDPL, ADHICS Tools and Risks for ADHICS, SOC 2 Tools and Risks for SOC 2, HIPAA Tools and Risks for HIPAA, DPDPA Tools and Risks for India DPDPA, and UAE IA Tools and the V1.0 Original for UAE IA |
| **Live dashboards** | Compliance gauge, KPI tiles, programme health, status, family, priority, maturity radar, applicability, SoA, heatmap, priority gaps and recent changes. Updates arrive in real time over Server-Sent Events |
| **Controls explorer** | Family → category → control tree with full-text search and filters for family, status, priority, compliance category, applicability, SoA, ISO 27002 attributes, PCI DSS attributes (v4.0 status, goal, applies to, SAQ A) ISO 9001 attributes (PDCA phase, quality principles, documented information) and ISO 42001 attributes (AI life-cycle stage, AI objectives, NIST AI RMF function, AI role) NIST CSF attributes (change from CSF 1.1, risk party, ISO 27001 theme) GDPR attributes (applies to, Art. 5 principles, documentation, fine tier) UAE PDPL attributes (role, Art. 5 controls, documentation, comparison with the GDPR, Executive Regulations) ADHICS attributes (control category, control type, healthcare specifics, Service Provider, standard reference) SOC 2 attributes (trust services category, COSO component and principle, control type, 2022 points of focus) HIPAA attributes (rule, standard or required/addressable specification, applies to, documentation, 2025–2027 rulemaking) and India DPDPA attributes (applies to, in force, Schedule penalty, basis, documentation, comparison with the GDPR); CSV export |
| **My assessment** | Your own assessment, saved in your browser only. Edit status, SoA, evidence, owners, notes and action items; save score snapshots; back up and restore as `.json` |
| **Risk register** | Likelihood × impact register with a 5 × 5 heatmap, treatment, owner, due date and linked controls, in every framework except UAE IA |
| **ISMS Tools** | Gap assessment, SoA workbench, asset inventory, policies and procedures, evidence register, internal audit, corrective actions, management review, KPIs, and a 482-template ISMS library in four document tiers, each template mapped to clauses and Annex A |
| **PCI DSS Tools** | SAQ eligibility wizard, readiness checklist, requirement responses (In Place / CCW / N/A / Not Tested / Not in Place), CDE scope, account data discovery, targeted risk analyses, testing schedule, scripts, keys, third parties, policies, evidence requests, compensating controls, remediation, AOC milestones, official resources, and a 112-template PCI DSS library in four document tiers, covering all 280 requirements |
| **QMS Tools** | Gap assessment of all 65 ISO 9001 requirements, clause 4.3 applicability, context, interested parties, processes, objectives, changes, competence, calibration, documented information, suppliers, design, nonconforming outputs, customer feedback, KPIs, internal audit, management review, corrective action and improvement, and a 111-template ISO 9001 library covering all 65 requirements |
| **AIMS Tools** | Gap assessment of all 70 ISO 42001 requirements and controls, Statement of Applicability for the 38 Annex A controls, AI roles and intended purpose, interested parties, AI system inventory, AI objectives, AI system impact assessments, changes, competence and AI literacy, documented information, datasets, model releases, AI suppliers, information for users, AI incidents, KPIs, internal audit, management review, corrective action and improvement, and a 96-template ISO 42001 library covering all 70 items |
| **CSF Tools** | Self-assessment of all 106 NIST CSF 2.0 subcategories, Organizational Profile with current and target Tier per subcategory, Implementation Tiers, organizational context, legal requirements, risk appetite, roles, policies, oversight, supplier risk (C-SCRM), assets, threats, vulnerabilities, risks, changes, access reviews, training, backups, platform baselines, resilience, monitoring, incidents, communications, exercises, an action plan, and a 91-template NIST CSF library covering all 106 subcategories |
| **GDPR Tools** | Gap assessment of all 60 GDPR requirements, applicability and maturity, privacy roles and the DPO, policies, training, supervisory authority and government requests, record of processing activities (Art. 30), legal bases and legitimate interests assessments, consent, privacy notices, retention, data subject requests with the one-month deadline (Art. 12(3)), automated decisions, DPIAs, privacy by design, security measures (Art. 32), processors and joint controllers, international transfers and TIAs, personal data breaches with the 72-hour deadline (Art. 33), audits, an action plan, and a 104-template GDPR library covering all 60 requirements |
| **UAE PDPL Tools** | Gap assessment of all 65 UAE PDPL requirements, applicability and maturity, scope (free zones and sector laws), privacy roles and the DPO, policies, training, the UAE Data Office and grievances (30 days, Art. 25), record of personal data, processing grounds, consent, privacy notices, retention, rights requests and breaches on internal targets you can change (30 days, 72 hours), automated decisions, impact assessments, privacy by design, security measures, processors, cross-border transfers, audits, Executive Regulations readiness, an action plan, and a 96-template UAE PDPL library covering all 65 requirements |
| **ADHICS Tools** | Gap assessment of all 147 ADHICS items, Statement of Applicability, a control category wizard, the ISGC and HIIP Workgroup, compliance reports to DoH, the DoH baseline policies, assets, medical devices and IoMT, access, physical security, changes, backups (DoH Circular 191/2026), vulnerabilities, cloud, privacy records, third parties, incidents on the DoH Incident Notification Matrix, data breaches on the 72-hour clock, continuity, audits and DoH findings, KPIs, an action plan, and a 129-template ADHICS library covering all 147 items |
| **SOC 2 Tools** | A scoping wizard, readiness assessment of all 61 criteria, criteria in scope, the system description (DC 200), control matrix, evidence requests (PBC list), Type 2 test samples, exceptions and management responses, CUECs, subservice organisations, SOC reports and bridge letters, the operational records auditors sample, incidents, privacy requests and breaches on internal clocks, a watch list for the proposed 2027 criteria, audits, KPIs, an action plan, and a 132-template SOC 2 library covering all 61 criteria |
| **HIPAA Tools** | An applicability wizard, readiness assessment of all 121 requirements, applicability with addressable decisions, the security risk analysis and ePHI inventory, safeguards, contingency tests and security incidents, breaches on the 60-day clocks, rights requests on the access, amendment and accounting clocks, business associate agreements, officials, policies, training, evaluations, a HIPAA Rules update watch, a remediation plan, and a 113-template HIPAA library covering all 121 requirements |
| **DPDPA Tools** | An applicability and role wizard, a gap and maturity assessment of all 72 requirements on a 0–4 scale, applicability, roles and the published contact, the personal data inventory, grounds and legitimate uses, notices (rule 3), consent, retention and the three-year erasure clock for large platforms, rights requests, grievances on the published period (at most 90 days), children's verifiable consent, the rule 6 safeguards, the Significant Data Fiduciary 12-month cycle, processors, transfers outside India, Government calls for information, breaches on the 72-hour clock, Board matters with the 60-day appeal window, the commencement watch, penalty exposure, an action plan, and a 109-template DPDPA library covering all 72 requirements |
| **UAE IA Tools** | A 121-template UAE IA library in four document tiers (policies, standards and methodologies, procedures and plans, records and registers), covering all 188 UAE IA controls, with a pre-filled Statement of Applicability, gap workbook and evidence register |
| **Reports** | Executive summary, Statement of Applicability (for ISO 9001: applicability under clause 4.3; for NIST CSF: the Organizational Profile; for GDPR, UAE PDPL and India DPDPA: the applicability of their requirements), complete control report, gap and remediation report, and the risk register; as PDF (print), styled Excel or CSV |
| **Accessible and responsive** | Works on desktop, tablet and phone; keyboard and screen-reader friendly, WCAG AA contrast, 12 px minimum text, touch-sized targets and consistent SVG icons |

---

## Landing page and compliance library

The landing page opens with an animated hero:

- a **3D OCH emblem**: a terracotta shield with real depth and a glass front, circled by a glowing orbit ring. It sways gently and, on a computer, tilts towards your mouse pointer. With your device's *reduce motion* setting on, it stays still at an angle.
- a typewriter line that cycles through the framework names ("Track compliance for ISO/IEC 27001…")
- four stat cards: regulations and standards, live dashboards, controls tracked and average compliance. Each card has its own colour and icon, a count that animates up, a short line of context (such as how many frameworks are live, or the average controls per framework) and a progress bar for the live share and the average score. On a computer, a soft spotlight follows your pointer across the card and the card lifts slightly.

![The 3D OCH emblem in the landing hero](docs/images/hero-logo.webp)

The emblem is drawn with CSS 3D layers rather than WebGL, so it costs little to run and needs no extra download.

![The four stat cards under the landing hero](docs/images/landing-stats.webp)

Each landing section heading has a short accent bar in the spot colour.

### Paper background, night and day modes

Every page sits on a **paper background**: a full-page WebGL drawing of a scanned sheet of printed stock, with fibre grain, a softly crumpled surface under a slanted light, fold lines, a fine 45° halftone dot print and a soft edge vignette. The sheet drifts slightly as you scroll. On a computer, a trail of halftone dots lights up behind your mouse pointer, and a click sends a ring of dots outward.

The background redraws only when something changes (scrolling, resizing, switching mode, moving the pointer), so it does not run in the background while you read. With your device's *reduce motion* setting on, the sheet stays still and the pointer trail and rings are off. Touch screens get no pointer trail, and a browser without WebGL shows a plain dot texture instead.

The colours are monochrome with one warm spot colour:

| Mode | Paper | Cards | Text | Spot colour |
|---|---|---|---|---|
| **Night** (default) | pure black `#000000` | near-black `#111111` | warm white `#f7f7f7` | terracotta `#e06a4a` |
| **Day** | light grey `#d6d6d5` | warm white `#fdfcfb` | charcoal `#1e1e1e` | deep terracotta `#a33318` |

Buttons, links, the hub title and the 3D emblem use the spot colour. Framework colours, the status colours and the stat-card colours stay as they are.

Switch between night and day with the **sun/moon button** at the right of the header (beside the menu button on a phone). Night shows the sun, day shows the moon, and the icons turn as they swap. In browsers that support it, the new mode spreads out in a circle from the button. Your choice is remembered in your browser and applied before the page appears, so there is no flash of the other mode. Charts redraw in the new mode's colours.

![The hub in night mode (left half) and day mode (right half)](docs/images/night-day.webp)

### Menu

The header menu shows an icon beside each link and highlights the page you are on with a tinted pill and, on wider screens, a gradient underline. Once you scroll, the header turns more solid and shows a thin glow line along its bottom edge. On phones and short landscape screens, it slides away while you scroll down and returns when you scroll up.

On a phone, the menu button opens a panel with a large row for each link, each with an icon and an arrow. The button turns into a close (X) button while the panel is open. The panel closes when you choose a link, tap outside it or press Escape, and keyboard focus moves into it when it opens.

<img src="docs/images/phone-menu.webp" width="300" alt="The menu open on a phone">

Below the hero, the **Compliance library** lists every framework as a card, grouped so the library stays easy to browse as it grows. Each card shows:

- the framework's icon, name and short description
- its issuer and library ID (for example *ISO/IEC · `int-iso-27001-2022`*)
- its live score ring
- its status, category and jurisdiction
- its control count

**Group by** one of three trees, or show all cards in one list:

| Group by | Groups | Built-in frameworks |
|---|---|---|
| **Discipline** (default): what it protects | Information Security & Cyber · Data Protection & Privacy · Payments & Financial Services · Cloud & Service Assurance · Sector-Specific Security · Resilience & Continuity · AI & Emerging Technology · Governance, Risk & Quality | UAE IA, ISO 27001, NIST CSF · GDPR, UAE PDPL, HIPAA, India DPDPA · PCI DSS · SOC 2 · ADHICS · ISO 42001 · ISO 9001 |
| **Jurisdiction**: where it applies | International · regions (European Union, GCC) · countries, with emirates, states and free zones under their country | ISO 27001, ISO 9001, ISO 42001, PCI DSS · GDPR · UAE IA, UAE PDPL, ADHICS (Abu Dhabi) · NIST CSF, SOC 2, HIPAA · India DPDPA |
| **Type**: how binding it is | Laws & Regulations · Certifiable Standards · Industry & Contractual · Attestation Reports · Frameworks & Guidance | UAE IA, GDPR, UAE PDPL, ADHICS, HIPAA, India DPDPA · ISO 27001, ISO 9001, ISO 42001 · PCI DSS · SOC 2 · NIST CSF |

Only groups that hold a framework are shown. A row of jump links above the groups takes you to any group and shows how many frameworks it has.

Narrow the library with the filters (discipline, jurisdiction, type, sector and status: Live, Coming soon, My frameworks, Switched off) or a search over name, issuer and library ID. A framework for *All sectors* counts for every sector you pick. Your grouping and filters are saved in your browser.

Below the library, the [Why Open Compliance Hub?](#why-open-compliance-hub) section shows live numbers, the hub's differentiators, the **Modular by design** explorer and the steps to get started.

Each framework has a library ID built as `<jurisdiction>-<issuer>-<instrument>-<version>`, with ISO 3166 codes for the jurisdiction (`int` for international, `ae-az` for Abu Dhabi):

| Framework | Library ID |
|---|---|
| ISO/IEC 27001:2022 | `int-iso-27001-2022` |
| PCI DSS v4.0.1 | `int-pcissc-dss-4.0.1` |
| ISO 9001:2015 | `int-iso-9001-2015` |
| ISO/IEC 42001:2023 | `int-iso-42001-2023` |
| NIST CSF 2.0 | `us-nist-csf-2.0` |
| GDPR | `eu-gdpr-2016-679` |
| SOC 2 | `us-aicpa-soc2` |
| HIPAA | `us-hhs-hipaa` |
| UAE IA | `ae-tdra-ia-1.1` |
| UAE PDPL | `ae-fed-pdpl-2021` |
| ADHICS | `ae-az-doh-adhics` |
| India DPDPA | `in-fed-dpdpa-2023` |

A library ID also works as a link: `#/f/int-iso-27001-2022` opens the ISO 27001 tab, `#/f/qms` opens ISO 9001, `#/f/aims` opens ISO 42001, `#/f/csf` opens NIST CSF, `#/f/eu-gdpr` opens GDPR, `#/f/pdpl` opens UAE PDPL, `#/f/adhics-v2` opens ADHICS, `#/f/tsc` opens SOC 2, `#/f/45-cfr-164` opens HIPAA and `#/f/dpdp` opens India DPDPA.

### Choose your frameworks

Not every organisation needs every framework. Each card in the library has an **On / Off** switch, so you can keep only the regulations and standards that apply to you.

![Animated walkthrough: switching frameworks off and on, and the counters following the selection](docs/animations/frameworks.webp)

When you switch a framework off:

- the card is dimmed but still opens with **Open →**
- the four counters recalculate straight away and count only the frameworks you keep on:
  - **Regulations & standards**: the frameworks switched on
  - **Live dashboards**: the live frameworks switched on
  - **Controls tracked**: the controls of those frameworks
  - **Average compliance**: the average score of the live frameworks switched on
- the framework disappears from the tab bar at the top, and from the typed line in the hero
- a note under the counters, such as *"Showing your 10 of 12 frameworks · 2 switched off in the library below"*, has a **Switch all on** link to undo everything

Pick **My frameworks** or **Switched off** in the status filter to see each group. Your selection is saved in your browser only, stays after a reload, and does not change what anyone else sees.

---

## Template library

The **Template library** brings the templates of every standard, regulation and framework together on one page. Open it from **Template library** in the header, the **<img src="docs/icons/library.svg" width="16" height="16" alt=""> Templates** tab, or **Browse templates →** under the compliance library.

![Animated walkthrough: the Template library tree, breadcrumbs, filters and the link to the framework's own tools](docs/animations/templates.webp)

Templates cascade in four levels:

| Level | What it holds | Example |
|---|---|---|
| **Discipline** | the library's discipline groups | Information Security & Cyber |
| **Framework** | each standard or regulation in that discipline | ISO 27001 |
| **Category** | the framework's template categories | 02.1 · Major ISMS Policies & Procedures |
| **Template** | the document itself, with its ID, tier, type and mapping | `ISMS-PP-IAM-001` |

On the page you can:

- **browse** the tree on the left (it folds into a *Browse by standard & regulation* panel on phones); counts show how many templates each branch holds
- **follow the breadcrumbs** (*Template library › Information Security & Cyber › ISO 27001 › category*) back up the tree
- **search and filter across every framework at once**: template ID, title, clause or control, jurisdiction, document tier, type, and available or pending
- **group by topic or by tier**, and expand or collapse every category
- **download** a template straight from the list

All templates in the library (ISO 27001, PCI DSS, UAE IA, ISO 9001, ISO 42001, NIST CSF, GDPR, UAE PDPL, ADHICS, SOC 2, HIPAA and India DPDPA) are released under the same [MIT License](LICENSE) as the portal. The **<img src="docs/icons/file-text.svg" width="16" height="16" alt=""> Licence** button in each framework's template tool opens it. Where templates reuse third-party control data (ISO 27001 and PCI DSS), the tool also links to the **third-party notices** that those data licences require.

Every framework in the library is listed, including those without templates yet, so the tree always shows the whole library. Today twelve libraries are published: **482 ISO 27001 templates**, **112 PCI DSS v4.0.1 templates**, **121 UAE IA templates**, **111 ISO 9001 templates**, **96 ISO 42001 templates**, **91 NIST CSF templates**, **104 GDPR templates**, **96 UAE PDPL templates**, **129 ADHICS templates**, **132 SOC 2 templates**, **113 HIPAA templates** and **109 India DPDPA templates**. Templates for other frameworks appear here as they are added.

Each set of templates also stays in its framework's **Tools** tab, and the two link to each other: **Open in ISO 27001 tools →** from the library, and **<img src="docs/icons/library.svg" width="16" height="16" alt=""> All frameworks** or the *Template library* note from the framework's template tool.

When you focus on one framework, the tier cards use that library's own tier names, such as *Standards & Methodologies* for UAE IA.

The library has its own links, which you can bookmark or share:

| Link | Opens |
|---|---|
| `#/templates` | the whole library |
| `#/templates/d:infosec` | one discipline |
| `#/templates/iso27001` | one framework |
| `#/templates/iso27001/<category>` | one category of a framework |

---

## Framework tabs: the common layout

Every framework page follows the same layout, so once you know one tab you know them all:

- **Breadcrumb:** *Library › discipline › type › jurisdiction › name*, for example *Library › Sector-Specific Security › Laws & Regulations › Abu Dhabi, United Arab Emirates › ADHICS*. Each step opens the library grouped that way, at that group.
- **Header:** icon, name, status pill (Live / Coming soon), category, jurisdiction, version and last-updated date.
- **Data source switch:** <img src="docs/icons/globe.svg" width="16" height="16" alt=""> **Live portal** or <img src="docs/icons/pencil.svg" width="16" height="16" alt=""> **My assessment** (see the next section).
- **Live indicator:** shows "Live updates on" while the real-time connection is active. When the published data changes, the dashboard refreshes by itself.
- **Scope switch:** view *All* controls or one group. For UAE IA the groups are *Management* and *Technical*; for ISO 27001 they are *ISMS clauses* and *Annex A*; for ISO 9001 they are *Management system* (clauses 4–7, 9–10) and *Operation* (clause 8); for ISO 42001 they are *AIMS clauses* and *Annex A*; for NIST CSF they are *Govern* and *Identify, Protect, Detect, Respond, Recover*; for ADHICS they are *Section A – Governance and framework* and *Section B – Control requirements*; for SOC 2 they are *Common criteria (Security)* and *Additional criteria*; for HIPAA they are the rules (*General provisions*, *Security Rule*, *Breach Notification Rule*, *Privacy Rule*).
- **Sub-tabs:**

| Sub-tab | What it shows |
|---|---|
| <img src="docs/icons/chart-column.svg" width="16" height="16" alt=""> Dashboard | KPIs and charts for the selected scope |
| <img src="docs/icons/receipt-text.svg" width="16" height="16" alt=""> Controls | Searchable controls explorer (*Requirements* for ISO 9001, GDPR and UAE PDPL, *Subcategories* for NIST CSF) |
| <img src="docs/icons/briefcase-business.svg" width="16" height="16" alt=""> ISMS Tools | ISO 27001 toolkit (ISO 27001 only) |
| <img src="docs/icons/briefcase-business.svg" width="16" height="16" alt=""> QMS Tools | ISO 9001 toolkit (ISO 9001 only) |
| <img src="docs/icons/briefcase-business.svg" width="16" height="16" alt=""> AIMS Tools | ISO 42001 toolkit (ISO 42001 only) |
| <img src="docs/icons/briefcase-business.svg" width="16" height="16" alt=""> CSF Tools | NIST CSF toolkit (NIST CSF only) |
| <img src="docs/icons/briefcase-business.svg" width="16" height="16" alt=""> GDPR Tools | GDPR toolkit (GDPR only) |
| <img src="docs/icons/briefcase-business.svg" width="16" height="16" alt=""> UAE PDPL Tools | UAE PDPL toolkit (UAE PDPL only) |
| <img src="docs/icons/briefcase-business.svg" width="16" height="16" alt=""> ADHICS Tools | ADHICS toolkit (ADHICS only) |
| <img src="docs/icons/briefcase-business.svg" width="16" height="16" alt=""> SOC 2 Tools | SOC 2 toolkit (SOC 2 only) |
| <img src="docs/icons/briefcase-business.svg" width="16" height="16" alt=""> HIPAA Tools | HIPAA toolkit (HIPAA only) |
| <img src="docs/icons/triangle-alert.svg" width="16" height="16" alt=""> Risks | Risk register with heatmap (ISO 27001, PCI DSS, ISO 9001, ISO 42001, NIST CSF, GDPR, UAE PDPL, ADHICS, SOC 2 and HIPAA) |
| <img src="docs/icons/repeat.svg" width="16" height="16" alt=""> 2013 → 2022 / 1.1 → 2.0 | Transition mapping (ISO 27001 and NIST CSF) |
| <img src="docs/icons/files.svg" width="16" height="16" alt=""> Reports & tools | Reports, exports, backup & restore |
| <img src="docs/icons/book-open.svg" width="16" height="16" alt=""> Overview | Description of the framework |
| <img src="docs/icons/briefcase-business.svg" width="16" height="16" alt=""> UAE IA Tools | The UAE IA template library (UAE IA only) |
| <img src="docs/icons/folders.svg" width="16" height="16" alt=""> V1.0 Original | The original UAE IAR dashboard page (UAE IA only) |

Charts are interactive. Click a family bar or a heatmap tile and the explorer opens, filtered to those controls.

---

## Two modes: Live portal and My assessment

| | <img src="docs/icons/globe.svg" width="16" height="16" alt=""> Live portal | <img src="docs/icons/pencil.svg" width="16" height="16" alt=""> My assessment |
|---|---|---|
| **Data** | The published compliance posture of the portal | Your own organisation's assessment |
| **Where it is stored** | On the server | **Only in your browser** (`localStorage`). Nothing is sent to the server |
| **Editing** | Read-only | Full editing of every control, risk and tool |
| **Dashboards and reports** | Built from published data | Built from your data, live as you edit |
| **Backup** | n/a | Download and restore a `.json` backup at any time |

When you switch to **My assessment** for the first time, you choose how to start:

- <img src="docs/icons/clipboard-list.svg" width="16" height="16" alt=""> **Start from the published status:** copy the current portal statuses, then adjust them.
- <img src="docs/icons/badge-plus.svg" width="16" height="16" alt=""> **Start a blank assessment:** every control starts as *Not implemented*.
- <img src="docs/icons/folder-open.svg" width="16" height="16" alt=""> **Restore a backup (.json):** from this portal, or from the original UAE IAR dashboard (V1.0).

Once My assessment is on, a **workspace bar** appears under the framework header. It shows:

- how many controls you have changed and the time of the last save
- a field for your **organisation / entity name**
- **<img src="docs/icons/save.svg" width="16" height="16" alt=""> Backup**, **<img src="docs/icons/folder-open.svg" width="16" height="16" alt=""> Restore** and **↺ Reset** buttons

Each framework keeps its own separate assessment. You can switch back to the Live portal at any time without losing your data.

### What you can edit in each tab

My assessment works the same way in all 12 frameworks. Every tab and tool below is editable, and every change is saved in your browser as you make it.

| Tab | What you can do in My assessment |
|---|---|
| **Dashboard** | Every chart and KPI recalculates from your data; save a score snapshot to the assessment history |
| **Controls** | Change a status straight from the list, or open a control to edit its status, SoA decision, owner, due date, remarks, justification, evidence, notes and action items (add, tick off, delete). Select several controls to set their status or SoA in one go. Search, filter, expand or collapse families and export CSV |
| **Tools** | Registers: add, edit, delete and search entries, import and export CSV and raise a corrective action from a row. Questionnaires: answer each question, add notes and apply the answers to control statuses. SoA and applicability workbenches: set applicability, justification and maturity per control. Wizards: answer the questions and apply the result. Template and resource tools open from the same list |
| **Risks** | Add, edit and delete risks, filter them and use the likelihood × impact heat map |
| **Reports** | PDF, Excel and CSV reports built from your own data, plus a backup download |
| **Overview, transition and version tabs** | Open as reference alongside your assessment |

Backup, reset (to the published status, blank, or the live portal) and restore work from the workspace bar on every tab. The whole flow, from starting an assessment to restoring a backup, is tested in a browser across all 12 frameworks.

---

## UAE IA tab

The UAE IA tab holds the complete **UAE Information Assurance Regulation V1.1** control library.

### Dashboard

The dashboard includes:

- **Compliance score** gauge and KPI tiles (applicable, fully implemented, partial, planned, not implemented)
- **Programme health:** implementation rate, fully implemented, documentation and evidence coverage, action items closed, SoA applicable
- **Compliance categories:** a ring per category (risk management, security operation, architecture design, access control, disaster recovery, communications)

![Animated walkthrough: the UAE IA dashboard with an example assessment, its scope switch, programme health, compliance categories and status by family](docs/animations/dashboard.webp)

It also has these charts:

- status distribution (doughnut)
- controls by family (stacked by status)
- priority progress (fully implemented out of the total for each priority)
- by priority (P1 Critical → P4 Low)
- family maturity radar
- Management vs Technical
- applicability
- Statement of Applicability

At the bottom are a **family heatmap** (colour-coded by score), **priority gaps** (the highest-priority controls not yet implemented) and **recently updated** controls.

### Controls explorer

The explorer is a tree: family → category → control. Expand a control to see:

- the **control requirement** and **sub-controls**
- **implementation guidance**
- **expected evidence**
- priority, compliance category, applicability and current status

Search and filter by family and status from the toolbar. The other filters (priority, compliance category, applicability, SoA and each framework's own attributes) sit under **More filters**; the button shows how many of them are active, and they stay applied when the group is folded away. Use **Expand all** and **Collapse all**, or export the filtered list to CSV.

![Animated walkthrough: the controls explorer, searching and opening a control, and filtering by status and priority with More filters](docs/animations/explorer.webp)

### Reports & tools

This sub-tab has the report cards (see [Reports and exports](#reports-and-exports)), backup and restore, and featured utilities.

### V1.0 Original

The original *UAE IAR self-assessment dashboard* (V1.0) is kept **unchanged** in its own tab. It runs in a secure sandbox, and any self-assessment data you enter there stays in your own browser. Backups from V1.0 can be restored into My assessment in the new portal, and backups from the portal open in V1.0, because both use the same JSON format.

Use **Open full screen** to work in V1.0 on its own page, or **Clear my local data** to start over.

V1.0 has its own compliance overview (overall score and a ring per compliance category), status radar, quick stats by priority (P1–P4), applicability and priority status, report exports (PDF and Excel), backup and restore, and the family → control list. The animation shows V1.0 in its tab, restoring a backup exported from My assessment:

![Animated walkthrough: V1.0 Original and restoring a My assessment backup into it](docs/animations/v1.webp)

---

## UAE IA in My assessment mode

In My assessment mode, the whole UAE IA tab works on **your own data**. Every chart, KPI and report recalculates as you edit. The animation shows the whole flow: start an assessment, name your organisation, update a control, see the dashboard recalculate, save a snapshot and download a backup.

![Animated walkthrough: starting My assessment, editing a control, saving a snapshot and backing up](docs/animations/assessment.webp)

### Dashboard on your data

The workspace bar shows your organisation name, the number of controls you changed and when you last saved. The score and charts reflect your assessment, not the published one.

### Assessment history (score snapshots)

Click **<img src="docs/icons/camera.svg" width="16" height="16" alt=""> Save snapshot** after each review. The **Assessment history** chart then plots your compliance score and fully-implemented rate over time, so you can show progress quarter by quarter.

### Control editor

Expand any control to edit:

| Field | Purpose |
|---|---|
| Status | Fully implemented, partially implemented, planned, not implemented, not applicable, not assessed |
| SoA applicability | YES (applicable) or NO (excluded) |
| SoA justification | Why the control is included or excluded |
| Owner and due date | Who is responsible, and by when |
| Status remarks | Short note on the current state |
| Evidence and evidence link | What proves the control and where it lives |
| Entity notes and auditor notes | Separate notes for the organisation and the assessor |
| Action items | To-do list per control with owner, due date and done flag |

You can also change a status straight from the list without opening the control. Changes save automatically.

### Reports from your data

In My assessment mode, every report (PDF, Excel and CSV) is generated from your browser data. Excel and CSV files are built on the fly in your browser and never stored on the server.

### Backup and restore

Download your whole assessment as `.json` (compatible with the original UAE IAR dashboard), or restore a previous backup.

---

## UAE IA Tools and template library

The **UAE IA Tools** tab holds the **<img src="docs/icons/package.svg" width="16" height="16" alt=""> UAE IA template library**, a documentation toolkit for the UAE Information Assurance Regulation. It has **121 templates**, all ready to download, and together they map to all 188 UAE IA controls. You find it in the UAE IA Tools tab and in the [Template library](#template-library) under *Information Security & Cyber*.

![Animated walkthrough: the UAE IA template library in the UAE IA Tools tab and in the Template library](docs/animations/uae-templates.webp)

| Tier | Documents | Templates | Examples |
|---|---|---|---|
| **1** | Policies | 18 | Information Security Policy, Risk Management Policy, Access Control Policy, Acceptable Use Policy |
| **2** | Standards & methodologies | 21 | Risk Assessment Methodology, Information Classification and Handling Standard, BYOD Standard, Leadership Commitment Statement |
| **3** | Procedures & plans | 28 | Information Systems Authorization, Awareness and Training Programme, Pre-Employment Screening, Incident Response Plan, Information Systems Continuity Plan |
| **4** | Records, registers & forms | 54 | Risk Register, Risk Treatment Plan, Statement of Applicability, Roles and Responsibilities Matrix, User Access Review Record |

The 16 categories follow the regulation: one for each **management family M1–M6** (strategy and planning, risk management, awareness and training, human resources security, compliance, performance evaluation) and each **technical family T1–T9** (asset management to continuity management), plus **Assessment & Evidence**.

Every template carries:

- a **template ID**, such as `IA-GOV-001` or `IA-ACC-005`
- its **type** and **document tier**
- the **UAE IA controls** it supports (search `T5.2.4` to find the templates for that control)

The policies, standards and procedures are **Word documents**. Each has a control block (ID, owner, version, classification, control mapping), then purpose, scope, the controls it covers with their sub-controls, implementation steps, roles, exceptions, records, the evidence an auditor will ask for, and an approval table. Registers and workbooks are **Excel files** with ready-made columns, drop-down lists and a guide sheet. Three workbooks come pre-filled:

- **Statement of Applicability** (`IA-RSK-005`): all 188 controls, ready for your applicability decision and justification
- **Gap assessment workbook** (`IA-ASM-001`): all 188 controls, with status, priority and owner columns
- **Evidence register** (`IA-ASM-002`): every expected evidence item from the control library

Replace the `[placeholders]` with your entity's details.

The full catalogue, with the tier, type, format and control mapping of every template, is in **[docs/uae-ia-template-library.md](docs/uae-ia-template-library.md)**.

---

## ISO/IEC 27001:2022 tab

The ISO tab covers the whole ISMS:

- **30 clause requirements** (C4.1 … C10.2), which are always applicable
- **93 Annex A controls** (A.5.1 … A.8.34), whose applicability is decided in the SoA, in four themes:

| Theme | Controls |
|---|---|
| Organizational (A.5) | 37 |
| People (A.6) | 8 |
| Physical (A.7) | 14 |
| Technological (A.8) | 34 |

### Dashboard

The dashboard has the same KPIs and programme-health panel as UAE IA. Use the scope switch to see **All**, **ISMS clauses** or **Annex A**.

![Animated walkthrough: ISO 27001 dashboard, Annex A scope and 2013 → 2022 transition](docs/animations/iso.webp)

It adds ISO-specific charts:

- **controls by clause / theme**, stacked by status
- **family maturity** radar
- **ISO/IEC 27002:2022 attributes:** control type (preventive, detective, corrective), information security properties (confidentiality, integrity, availability), cybersecurity concepts (identify, protect, detect, respond, recover), operational capabilities and security domains

Further down are the clauses vs Annex A split, the SoA gauge and the clause and theme **heatmap**.

Three more cards follow:

- **New in 2022:** progress on the 11 controls added in 2022 (A.5.7, A.5.23, A.5.30, A.7.4, A.8.9, A.8.10, A.8.11, A.8.12, A.8.16, A.8.23, A.8.28)
- **Risk register mini-map:** a likelihood × impact heatmap with counts by level
- **ISMS tools:** progress across the toolkit

### Controls explorer with 27002 attributes

The explorer has the usual filters, plus filters for:

- **new in 2022**
- **control type**
- **security properties**
- **cybersecurity concepts**
- **operational capabilities**
- **security domains**

Each control lists its **related controls** and the **ISO 27001:2013** controls it replaces, as clickable links.

### 2013 → 2022 transition

This sub-tab is for organisations moving from ISO 27001:2013 to 2022. Each 2022 control is shown with its 2013 predecessors and the type of change:

| Change type | Count |
|---|---|
| Direct | 71 |
| Merged | 42 |
| Renamed | 1 |
| New in 2022 | 11 |

In total, 114 controls from 2013 map onto the 93 controls of 2022. Search by a 2013 ID (for example `A.12.6.1`) to find where it went, filter by change type, and export the map to CSV.

---

## ISO 27001 in My assessment mode

Everything in the ISO tab is editable in My assessment mode: control statuses and SoA decisions, the risk register, and every ISMS tool. All of it is saved in your browser and included in your `.json` backup.

### Assessment history and tools progress

Save score snapshots after each review. The history chart then tracks your score over time, alongside progress for each ISMS tool.

### Control editor

The control editor works the same way as in UAE IA: status, SoA applicability and justification, owner, due date, evidence, notes and action items. It works for both clauses and Annex A controls.

### Risk register

Build your own risk register. Each risk records:

- asset, threat and vulnerability
- **likelihood** and **impact** (1–5), which give the score and level (Low, Medium, High, Critical)
- **treatment** (mitigate, transfer, avoid, accept), status, owner and due date
- **linked Annex A controls**, which are clickable
- notes or a treatment plan

The **heatmap** shows open risks by likelihood × impact. Filter by level, status or treatment, import risks from CSV, and export to CSV or PDF.

![Animated walkthrough: adding a risk and filtering by the heatmap](docs/animations/risks.webp)

### Reports from your data

Generate every report from your own assessment, including the risk register report.

---

## ISMS Tools (ISO 27001)

The **<img src="docs/icons/briefcase-business.svg" width="16" height="16" alt=""> ISMS Tools** sub-tab groups the tools by the Plan-Do-Check-Act cycle of an ISMS. Each tool card shows its clause or control references and your progress.

![Animated walkthrough: gap assessment, SoA workbench and the ISMS template library](docs/animations/tools.webp)

| Phase | Tool | What it does |
|---|---|---|
| **Plan** | <img src="docs/icons/compass.svg" width="16" height="16" alt=""> Gap assessment | 39 questions across clauses 4–10 and key Annex A areas. Answer *Yes*, *Partially*, *No* or *N/A*, add the document reference and comments, and get a readiness score per section. You can push the answers into control statuses with **Apply to controls** |
| **Plan** | <img src="docs/icons/clipboard-list.svg" width="16" height="16" alt=""> Statement of Applicability | Workbench for all 93 Annex A controls: applicability, justification, maturity level (Pending, Absent, In Progress, Established, Operational…) and status. Export to CSV, PDF or Excel |
| **Plan** | <img src="docs/icons/triangle-alert.svg" width="16" height="16" alt=""> Risk register | Opens the Risks tab |
| **Plan** | <img src="docs/icons/archive.svg" width="16" height="16" alt=""> Asset inventory | Information assets with type, owner, location, classification, criticality and related controls |
| **Support** | <img src="docs/icons/library.svg" width="16" height="16" alt=""> Policies & procedures | Register of mandatory documented information, policies and procedures, with owner, version and review status |
| **Support** | <img src="docs/icons/paperclip.svg" width="16" height="16" alt=""> Evidence register | Evidence for controls and requirements: type, location or link, owner, collection and expiry dates |
| **Check** | <img src="docs/icons/search.svg" width="16" height="16" alt=""> Internal audit | Audit checklist with result (conforming, observation, OFI, minor or major nonconformity), evidence reviewed and findings. Raise a corrective action from a nonconformity in one click |
| **Check** | <img src="docs/icons/landmark.svg" width="16" height="16" alt=""> Management review | Review meetings: inputs covered (9.3.2), decisions and actions (9.3.3) |
| **Check** | <img src="docs/icons/trending-up.svg" width="16" height="16" alt=""> Performance measurement | KPIs with measurement type, threshold, current value and follow-up |
| **Act** | <img src="docs/icons/wrench.svg" width="16" height="16" alt=""> Corrective actions | Nonconformities and improvements with root cause, action, owner, due date and status |
| **Library** | <img src="docs/icons/package.svg" width="16" height="16" alt=""> ISMS template library | 482 controlled ISMS templates in four document tiers and 37 categories, each mapped to ISO 27001 clauses and Annex A controls |

Every register supports **add, edit and delete**, **search and filter**, **CSV import and export**, and a **PDF** report. Some registers come with suggested starting rows (for example, the internal audit checklist starts with 34 items) that you can keep, edit or delete.

### ISMS template library

The library is a **controlled ISMS toolkit**: separate policies, standards, procedures, registers, forms and audit packs, rather than one large policy document. It has **482 templates**, sorted two ways.

**By document tier:**

| Tier | Documents | Purpose | Audience |
|---|---|---|---|
| **1** | Policies | Defines what must be done and why | All employees, management, external stakeholders |
| **2** | Manuals & Standards | Defines minimum requirements and system structure | IT teams, security managers, auditors |
| **3** | Procedures & Guidelines | Defines how to perform specific tasks | Operational staff, system administrators |
| **4** | Records & Forms | Provides evidence of compliance and execution | Auditors, compliance officers, management |

**By ISMS topic:** 37 categories, laid out as the folders of the toolkit (`00_Document_Control` to `27_Audit_Certification_Pack`), with:

- **02.1 Major ISMS Policies & Procedures**: 17 consolidated documents, one per ISMS domain, that set the requirements and the way to carry them out in one controlled document (from the Information Security Policy to Supplier & Cloud Security), with their own ID series `ISMS-PP-<domain>-001` (for example `ISMS-PP-IAM-001`) next to the domain templates (`ISMS-IAM-001` …)
- the physical-security series in eight sub-categories (20.1 Physical Access Control to 20.8 Physical Security Prevention)

Every template carries:

- a **template ID**, such as `ISMS-RSK-003` or `ISMS-PHY-ACC-001`
- its **tier** and **type**: policy, standard, procedure, plan, register, form, record, checklist, report…
- the **ISO/IEC 27001:2022 clause** and **Annex A controls** it supports

The mapping builds one audit trail: requirement → asset → risk → treatment → SoA control → policy / procedure → owner → evidence → KPI / KRI → internal audit → corrective action → management review.

In the portal you can:

- click a **tier card** to list only that tier, or switch the list between **By topic** and **By tier**
- **search** by template ID, title, type, clause or Annex A control (search `A.5.9` to see every template that supports that control)
- **filter** by category, by type, and by *Available* or *Pending upload*
- open and close each section, or use **Expand all** / **Collapse all**
- **download** a template once its file is published; until then it shows as *Pending upload*

| # | Categories |
|---|---|
| 00–05, 02.1 | ISMS Administration & Document Control · Context, Interested Parties & Scope · Leadership & Governance · Major ISMS Policies & Procedures · Information Security Risk Management · Statement of Applicability · Security Objectives, Planning & Performance |
| 06–11 | Asset & Information Classification · Identity & Access Management · Human Resources Security · Supplier & ICT Supply Chain Security · Cloud Security · Vulnerability, Patch & Configuration Management |
| 12–17 | Security Incident Management & Forensics · Logging, Monitoring & Threat Intelligence · Network & Endpoint Security · Cryptography & Key Management · Data Protection & Information Handling · Secure Development & Application Security |
| 18–20 | Change Management · Backup, Business Continuity & Disaster Recovery · Physical & Environmental Security |
| 20.1–20.8 | Physical Access Control · Physical Credential Management · Physical Key & Code Rotation · Physical Security Monitoring · Physical Audit Evidence · Physical Audit Findings · Physical Security Corrective Action · Physical Security Prevention |
| 21–27 | Legal, Regulatory & Compliance · Internal Audit · Management Review · Nonconformity, CAPA & Improvement · ISMS Metrics & Reporting · Security Exception Management · Certification & Audit Readiness |

All 482 templates are published and ready to download. The full catalogue, with the tier, type, clause and Annex A mapping of every template, is in **[docs/isms-template-library.md](docs/isms-template-library.md)**.

---|---|
| 00–05, 02.1 | ISMS Administration & Document Control · Context, Interested Parties & Scope · Leadership & Governance · Major ISMS Policies & Procedures · Information Security Risk Management · Statement of Applicability · Security Objectives, Planning & Performance |
| 06–11 | Asset & Information Classification · Identity & Access Management · Human Resources Security · Supplier & ICT Supply Chain Security · Cloud Security · Vulnerability, Patch & Configuration Management |
| 12–17 | Security Incident Management & Forensics · Logging, Monitoring & Threat Intelligence · Network & Endpoint Security · Cryptography & Key Management · Data Protection & Information Handling · Secure Development & Application Security |
| 18–23 | Change Management · Backup, Business Continuity & Disaster Recovery · Physical & Environmental Security · Legal, Regulatory & Compliance · Internal Audit · Management Review |
| 24–27 | Nonconformity, CAPA & Improvement · ISMS Metrics & Reporting · Security Exception Management · Certification & Audit Readiness |

> **Work in progress:** the template documents are being written and published category by category. The full list of templates still to be created and uploaded, with the ID, type, clause and Annex A mapping of each, is in **[docs/isms-template-library.md](docs/isms-template-library.md)**.

---|---|
| Gap Assessment Plan | Gap Assessment Plan (XLSX), Guidance on Gap Assessment (DOCX) |
| SOA | Statement of Applicability with Implementation Status (XLSX) |
| Risk Register | Risk Register (XLSX), Guidance for Completing Risk Register (DOCX) |
| Scope and Context | Scope (DOCX) |
| Asset Inventory | Asset Inventory (XLSX) |
| BC / DR | Business Continuity Plan (DOCX), Disaster Recovery Plan (DOCX) |
| Policy | Information Security Policy and Procedures (DOCX) |
| Awareness | Awareness and Training Plan (DOCX) |
| Management Review | Management Review Meeting (DOCX), Performance Measurement and Findings (XLSX) |
| ISMS Checklists | ISMS Implementation Checklist, Information Risk Checklist, Mandatory ISMS Documentation Checklist (DOCX) |
| Internal Audit | Internal Audit Plan (DOCX), Internal Audit Checklist (XLSX) |
| ROI | Return on Investment (DOCX) |

---

## PCI DSS v4.0.1 tab

The **<img src="docs/icons/credit-card.svg" width="16" height="16" alt=""> PCI DSS** tab covers the Payment Card Industry Data Security Standard v4.0.1:

- **Requirements 1–12** under the six PCI DSS goals, and **Appendices A1–A3** (multi-tenant service providers, SSL/early TLS for POS POI, designated entities). Use the scope switch to look at either group.
- **280 requirements**, each tagged with its **v4.0 status** (carried over from v3.2.1, new and effective immediately, or new and mandatory from 31 March 2025), its **goal**, **who it applies to** (all entities, service providers only …) and whether it is part of **SAQ A**.
- The **dashboard** adds a chart for each of these attributes. The **controls explorer** can filter by them, so you can, for example, list only the SAQ A requirements or the service-provider-only ones.
- **Risks** and **My assessment** work as they do for ISO 27001.

---

## PCI DSS Tools

The **<img src="docs/icons/briefcase-business.svg" width="16" height="16" alt=""> PCI DSS Tools** sub-tab groups its tools by **Scope → Assess → Operate & test → Validate & report**, ending with a page of official resources.

![Animated walkthrough: SAQ eligibility wizard, readiness checklist and requirement responses](docs/animations/pci.webp)

| Phase | Tool | What it does |
|---|---|---|
| **Scope** | <img src="docs/icons/compass.svg" width="16" height="16" alt=""> SAQ eligibility wizard | Answer a few questions about how you accept cards (merchant or service provider, volume, e-commerce, mail/telephone or card-present, storage). Get the likely SAQ (A, A-EP, B, B-IP, C, C-VT, P2PE, SPoC or D) and the validation route (SAQ or Report on Compliance). One click marks requirements outside that scope as not applicable |
| **Scope** | <img src="docs/icons/map.svg" width="16" height="16" alt=""> CDE scope & system inventory | System components sorted into CDE, connected-to / security-impacting and out of scope |
| **Scope** | <img src="docs/icons/search.svg" width="16" height="16" alt=""> Account data discovery & retention | Where account data is stored, in what form, why, for how long and how it is disposed of |
| **Assess** | <img src="docs/icons/circle-check.svg" width="16" height="16" alt=""> Readiness checklist | 71 practical checks across the 12 requirements. Mark each *Compliant*, *In progress*, *Not started* or *N/A*. You get a readiness score per requirement, *Required* / *New in v4.0* / *Best practice* badges, expand / collapse all, reset and export. **Apply to controls** sets requirement statuses from your answers |
| **Assess** | <img src="docs/icons/clipboard-list.svg" width="16" height="16" alt=""> Requirement responses | The finding for every requirement, using the values of the SAQ and ROC templates: *In Place*, *In Place with CCW*, *Not Applicable*, *Not Tested* or *Not in Place*. Add notes and filter by SAQ, v4.0 status or who the requirement applies to |
| **Assess** | <img src="docs/icons/scale.svg" width="16" height="16" alt=""> Targeted risk analyses | Analyses for flexible-frequency requirements (12.3.1) and the customized approach (12.3.2) |
| **Assess** | <img src="docs/icons/triangle-alert.svg" width="16" height="16" alt=""> Risk register | Opens the Risks tab |
| **Operate & test** | <img src="docs/icons/calendar-days.svg" width="16" height="16" alt=""> Testing & scanning schedule | Quarterly ASV and internal scans, penetration and segmentation tests, reviews and training, with last and next dates |
| **Operate & test** | <img src="docs/icons/puzzle.svg" width="16" height="16" alt=""> Payment page scripts · <img src="docs/icons/key-round.svg" width="16" height="16" alt=""> Keys & certificates · <img src="docs/icons/handshake.svg" width="16" height="16" alt=""> Third-party service providers · <img src="docs/icons/library.svg" width="16" height="16" alt=""> Policies & roles | The inventories and records that v4.0 asks for (6.4.3, 3.6 / 4.2.1.1, 12.8, x.1.1 / x.1.2) |
| **Validate & report** | <img src="docs/icons/paperclip.svg" width="16" height="16" alt=""> Evidence requests | A "provided by client" list, like the evidence portal of a QSA engagement: evidence, testing method, owner, due date and acceptance |
| **Validate & report** | <img src="docs/icons/brick-wall.svg" width="16" height="16" alt=""> Compensating controls worksheet · <img src="docs/icons/wrench.svg" width="16" height="16" alt=""> Remediation tracker · <img src="docs/icons/flag.svg" width="16" height="16" alt=""> Validation milestones & AOC | Everything you need to reach a signed Attestation of Compliance |
| **Resources & templates** | <img src="docs/icons/globe.svg" width="16" height="16" alt=""> Official resources & online tools | Links to the PCI SSC document library, SAQs, FAQs and the QSA, ASV and P2PE lists. It also gives examples of readiness checklists, data-discovery software and QSA audit portals |
| **Resources & templates** | <img src="docs/icons/package.svg" width="16" height="16" alt=""> PCI DSS template library | 112 ready-to-adapt policies, standards, procedures, plans, registers and forms, organised by requirement and mapped to all 280 PCI DSS v4.0.1 requirements |

Every register supports add, edit, delete, search, CSV import and export, and a PDF report.

### PCI DSS template library

The **<img src="docs/icons/package.svg" width="16" height="16" alt=""> PCI DSS template library** is a documentation toolkit for PCI DSS v4.0.1. It has **112 templates**, all ready to download, and together they map to all 280 requirements. You find it in the PCI DSS Tools tab and in the [Template library](#template-library) under *Payments & Financial Services*.

![Animated walkthrough: the PCI DSS template library in the Template library and in the PCI DSS Tools tab](docs/animations/pci-templates.webp)

| Tier | Documents | Templates | Examples |
|---|---|---|---|
| **1** | Policies | 14 | Information Security Policy, Network Security Controls Policy, Cryptographic Key Management Policy |
| **2** | Standards & programme documents | 22 | System Hardening Standard, PAN Masking and Protection Standard, Penetration Testing Methodology, Compliance Programme Charter |
| **3** | Procedures & plans | 27 | NSC Rule Set Review, Key Management, Change Management, Payment Page Script Management, Incident Response Plan |
| **4** | Records, registers & forms | 49 | System Component Inventory, Compliance Calendar, POI Device Inspection Checklist, Targeted Risk Analysis, Compensating Control Worksheet |

The 18 categories follow the standard: **Programme, Scope & Governance**, one category for each of **Requirements 1 to 12** (with separate categories for key management, third-party service providers and incident response), **Appendices A1–A3**, and **Validation & Reporting** (SAQ selection, evidence requests, compensating controls, customized approach and an AOC readiness checklist).

Every template carries:

- a **template ID**, such as `PCI-KEY-004` or `PCI-TST-005`
- its **type** and **document tier**
- the **PCI DSS v4.0.1 requirements** it supports (search `3.7.8` to find the templates for that requirement)

The policies, standards, procedures and forms are **Word documents**. Each has a control block (ID, owner, version, classification, requirement mapping), then purpose, scope, the requirements it covers, steps or checklists, roles, exceptions, records and an approval table. Registers and logs are **Excel workbooks** with ready-made columns, drop-down lists and a guide sheet. Replace the `[placeholders]` with your organisation's details.

The full catalogue, with the tier, type, format and requirement mapping of every template, is in **[docs/pci-dss-template-library.md](docs/pci-dss-template-library.md)**.

> SAQ guidance is indicative. Always read the eligibility criteria in the SAQ itself and confirm the right SAQ with your acquirer.

---

## ISO 9001:2015 tab (Quality Management System)

The **<img src="docs/icons/trophy.svg" width="16" height="16" alt=""> ISO 9001** tab covers **ISO 9001:2015 with Amendment 1:2024**, the international standard for a quality management system (QMS).

![Animated walkthrough: the ISO 9001 dashboard, a requirement with its clause 4.3 applicability, the QMS Tools and the ISO 9001 template library](docs/animations/iso9001.webp)

- **65 requirements** in clauses 4–10:

| Clause | Requirements |
|---|---|
| 4 Context | 5 |
| 5 Leadership | 5 |
| 6 Planning | 5 |
| 7 Support | 14 |
| 8 Operation | 24 |
| 9 Performance evaluation | 8 |
| 10 Improvement | 4 |

- Each requirement has a plain-language description, implementation guidance, expected evidence and a gap question.
- Requirements that list several items have them as sub-items: the process criteria in 4.4.1, the leadership commitments in 5.1.1, the controlled conditions in 8.5.1 and the management review inputs in 9.3.2.
- **Scope switch:** *Management system* (the clauses shared with ISO 27001 and other management-system standards) or *Operation* (clause 8).
- **Requirement attributes** on the dashboard and as explorer filters:
  - the **PDCA phase**
  - the seven **quality management principles**
  - the **documented information** required (maintain, retain or none)
  - whether the clause is **shared with ISO 27001** or **specific to ISO 9001**
  - the **2024 climate-change amendment** (4.1 and 4.2)
- **Applicability under clause 4.3:** ISO 9001 has no Statement of Applicability. A requirement can be *not applicable* only when it cannot be applied within the QMS scope, and only if that does not affect product and service conformity or customer satisfaction.
  - The tab, dashboard and reports say *Applicable* / *Not applicable* and *Justification (clause 4.3)*, and call controls *requirements* and families *clauses*.
  - Requirements that are often justified as not applicable carry a *When it may not apply* note: measuring equipment, design and development, traceability, customer property and post-delivery activities.
- **Links to ISO 27001:** each shared clause links to the same clause in the ISO 27001 tab, so you can run an integrated management system. Every requirement also has its own link, such as `#/f/iso9001/c:8.3.1`.
- **Risks** and **My assessment** work as they do for ISO 27001.

> The tab is built on ISO 9001:2015 including Amendment 1:2024. If your certification is against a later edition, check the changes with your certification body.

---

## QMS Tools (ISO 9001)

The **<img src="docs/icons/briefcase-business.svg" width="16" height="16" alt=""> QMS Tools** sub-tab groups 21 tools by **Plan → Support → Operate → Check → Act**, ending with the template library.

| Phase | Tools |
|---|---|
| **Plan** | <img src="docs/icons/clipboard-list.svg" width="16" height="16" alt=""> QMS gap assessment (65 questions, one per requirement) · <img src="docs/icons/circle-check.svg" width="16" height="16" alt=""> Applicability of requirements (4.3) · context: internal and external issues (including the climate-change decision) · interested parties and their requirements · process register (4.4) · risks & opportunities · quality objectives and plans · planning of changes (6.3) |
| **Support** | Competence and awareness matrix · monitoring & measuring equipment (calibration, 7.1.5) · documented information, pre-filled with every document and record ISO 9001 asks for |
| **Operate** | External providers (8.4) · design & development projects (8.3) · nonconforming outputs (8.7) |
| **Check** | Customer feedback & satisfaction (9.1.2) · monitoring & measurement KPIs (9.1) · internal audit programme across all clauses (9.2) · management review, with every required input (9.3) |
| **Act** | Nonconformity & corrective action (10.2) · improvement opportunities (10.1, 10.3) |

An out-of-tolerance instrument, a nonconforming output, a customer complaint or an audit finding raises a **corrective action** in one click. Every register supports add, edit, delete, search, CSV import and export, and a PDF report.

### ISO 9001 template library

The **<img src="docs/icons/package.svg" width="16" height="16" alt=""> ISO 9001 template library** is a documentation toolkit for a QMS. It has **111 templates**, all ready to download, and together they map to all 65 ISO 9001 requirements. You find it in the QMS Tools tab and in the [Template library](#template-library) under *Governance, Risk & Quality*.

| Tier | Documents | Templates | Examples |
|---|---|---|---|
| **1** | Quality Manual & Policies | 2 | Quality Manual, Quality Policy |
| **2** | Standards & Methodologies | 11 | QMS Scope Statement, Process Map, Risk and Opportunity Assessment Methodology, Supplier Evaluation Criteria |
| **3** | Procedures & Plans | 30 | Control of Documented Information, Calibration and Verification, Contract Review, Control of Nonconforming Outputs, Internal Audit |
| **4** | Records, Registers & Forms | 68 | Context Analysis (SWOT and PESTLE), Climate Change Relevance Assessment, Turtle Diagram, Nonconformity Report, Corrective Action Request, Management Review Minutes |

The 15 categories follow the clauses, from **4 · Context & QMS Scope** to **10 · Improvement & Corrective Action**, plus **Assessment & Certification**. That category holds pre-filled workbooks:

- the **gap assessment** of all 65 requirements
- the **clause 4.3 applicability record**
- the **mandatory documented information checklist**
- an **implementation plan** and a **certification readiness checklist**
- an **integrated management system map** of ISO 9001 and ISO/IEC 27001

Every template carries a **template ID** (such as `QMS-RES-008`), its type and tier, and the **ISO 9001 clauses** it supports (search `7.1.5` to find the calibration templates). Word documents and Excel workbooks follow the same layout as the other libraries. Replace the `[placeholders]` with your organisation's details.

The full catalogue is in **[docs/iso9001-template-library.md](docs/iso9001-template-library.md)**.

---

## ISO/IEC 42001:2023 tab (AI Management System)

The **<img src="docs/icons/bot.svg" width="16" height="16" alt=""> ISO 42001** tab covers **ISO/IEC 42001:2023**, the international standard for an artificial intelligence management system (AIMS). It applies to any organisation that develops, provides or uses AI systems.

![Animated walkthrough: the ISO 42001 dashboard and AI attributes, an Annex A control with its links, the AIMS Tools and the ISO 42001 template library](docs/animations/iso42001.webp)

- **70 items:** 32 requirements in clauses 4–10 and the 38 reference controls of Annex A.

| Part | Items | What it covers |
|---|---|---|
| 4 Context | 4 | Issues, the organisation's AI roles and intended purpose, interested parties, scope |
| 5 Leadership | 3 | Leadership and commitment, AI policy, roles |
| 6 Planning | 6 | AI risk assessment, risk treatment and Statement of Applicability, **AI system impact assessment**, AI objectives, changes |
| 7 Support | 7 | Resources, competence, awareness, communication, documented information |
| 8 Operation | 4 | Operational control, performing AI risk assessment, risk treatment and impact assessment |
| 9 Performance evaluation | 6 | Monitoring, internal audit, management review |
| 10 Improvement | 2 | Continual improvement, nonconformity and corrective action |
| Annex A | 38 | AI policies (A.2), internal organisation (A.3), resources (A.4), impact assessment (A.5), AI system life cycle (A.6), data (A.7), information for interested parties (A.8), use of AI systems (A.9), third parties and customers (A.10) |

- Each item has a plain-language description, implementation guidance, expected evidence and a gap question.
- **Scope switch:** *AIMS clauses* or *Annex A*.
- **AI attributes** on the dashboard (one chart each) and as explorer filters:
  - the **AI system life-cycle stage** (inception, design and development, verification and validation, deployment, operation and monitoring, re-evaluation and retirement, or governance across all stages)
  - the **AI objectives** of Annex C (accountability, AI expertise, data quality, environmental impact, fairness, maintainability, privacy, robustness, safety, security, transparency and explainability)
  - the **NIST AI RMF function** (Govern, Map, Measure, Manage)
  - the **AI role** it matters most to (developers and providers, users and deployers, providers supplying customers, or all)
  - for many items, an **indicative EU AI Act article**. This is an orientation aid, not a legal mapping.
  - clause requirements also show their **PDCA phase** and the **documented information** they require
- **Statement of Applicability (6.1.3):** as in ISO 27001, Annex A controls are selected through AI risk treatment and recorded with a justification.
- **Links to ISO 27001 and ISO 9001:** each shared clause links to the same clause in both tabs, and Annex A controls link to related ISO 27001 controls (for example A.6.2.8 event logs to 8.15 logging). Every item has its own link, such as `#/f/iso42001/c:A.5.4`.
- **Risks** and **My assessment** work as they do for ISO 27001.

> The tab is built on ISO/IEC 42001:2023, the first edition. If your certification body works with a later edition or amendment, check the changes with them.

---

## AIMS Tools (ISO 42001)

The **<img src="docs/icons/briefcase-business.svg" width="16" height="16" alt=""> AIMS Tools** sub-tab groups 22 tools by **Plan → Support → Operate → Check → Act**, ending with the template library.

| Phase | Tools |
|---|---|
| **Plan** | <img src="docs/icons/clipboard-list.svg" width="16" height="16" alt=""> AIMS gap assessment (70 questions) · <img src="docs/icons/circle-check.svg" width="16" height="16" alt=""> Statement of Applicability (38 Annex A controls, with maturity) · context, AI roles and intended purpose · interested parties · AI system inventory (with indicative EU AI Act category) · AI objectives · AI risk register · AI system impact assessments · planning of changes (6.3) |
| **Support** | Competence and AI literacy · documented information, pre-filled with every document and record ISO 42001 asks for |
| **Operate** | Datasets (A.7) · model releases: verification, validation and deployment (A.6) · AI suppliers and third parties (A.10) · information for users and interested parties (A.8) · AI incidents and concerns |
| **Check** | Monitoring of the AIMS and AI systems (9.1) · internal audit programme (9.2) · management review, with every required input (9.3) |
| **Act** | Nonconformity & corrective action (10.2) · continual improvement (10.1) |

An AI incident or concern raises a **corrective action** in one click. Every register supports add, edit, delete, search, CSV import and export, and a PDF report.

### ISO 42001 template library

The **<img src="docs/icons/package.svg" width="16" height="16" alt=""> ISO 42001 template library** is a documentation toolkit for an AIMS. It has **96 templates**, all ready to download, and together they map to all 70 ISO 42001 requirements and controls. You find it in the AIMS Tools tab and in the [Template library](#template-library) under *AI & Emerging Technology*.

| Tier | Documents | Templates | Examples |
|---|---|---|---|
| **1** | AIMS Manual & Policies | 2 | AI Management System Manual, AI Policy |
| **2** | Standards & Methodologies | 11 | AI Risk Assessment Methodology, Responsible AI Development Standard, Acceptable Use of AI Tools, AI Event Logging Standard |
| **3** | Procedures & Plans | 19 | AI System Impact Assessment, AI System Development Life Cycle, Data Management for AI, Human Oversight Plan, AI Incident Communication Plan |
| **4** | Records, Registers & Forms | 64 | AI System Inventory, Intended Purpose Statement, Impact Assessment Report, Fairness and Bias Worksheet, Verification and Validation Report, AI Supplier Due Diligence Questionnaire |

The 15 categories follow the clauses and Annex A areas, from **4 · Context, AI Roles & AIMS Scope** to **10 · Improvement & Corrective Action**, plus **Assessment, Mappings & Certification**. That category holds pre-filled workbooks:

- the **gap assessment** of all 70 requirements and controls
- the **mandatory documented information checklist**
- an **implementation plan** and a **certification readiness checklist**
- an **integrated management system map** of ISO/IEC 42001, ISO/IEC 27001 and ISO 9001, and an Annex A map to ISO/IEC 27001
- indicative **EU AI Act** and **NIST AI RMF** orientation maps

The pre-filled **Statement of Applicability** workbook for the 38 Annex A controls is in the AI risk category. Every template carries a **template ID** (such as `AIMS-IMP-003`), its type and tier, and the **ISO 42001 requirements and controls** it supports (search `A.5.4` to find the fairness templates). Replace the `[placeholders]` with your organisation's details.

The full catalogue is in **[docs/iso42001-template-library.md](docs/iso42001-template-library.md)**.

---

## NIST CSF 2.0 tab

The **<img src="docs/icons/landmark.svg" width="16" height="16" alt=""> NIST CSF** tab covers the **NIST Cybersecurity Framework (CSF) 2.0**, published by the US National Institute of Standards and Technology in February 2024. It is voluntary guidance that any organisation, of any size or sector, can use to understand, assess, prioritise and communicate its cybersecurity risks.

![Animated walkthrough: the NIST CSF dashboard and attributes, a subcategory with its NIST examples and ISO 27001 links, the 1.1 → 2.0 transition, the Organizational Profile with target Tiers and the NIST CSF template library](docs/animations/nistcsf.webp)

- **106 subcategories** in 22 categories and 6 functions, taken from NIST's own machine-readable CSF 2.0 catalog:

| Function | Categories | Subcategories | What it covers |
|---|---|---|---|
| GV Govern | 6 | 31 | Organizational context, risk management strategy, roles and responsibilities, policy, oversight, cybersecurity supply chain risk management |
| ID Identify | 3 | 21 | Asset management, risk assessment, improvement |
| PR Protect | 5 | 22 | Identity management, authentication and access control, awareness and training, data security, platform security, technology infrastructure resilience |
| DE Detect | 2 | 11 | Continuous monitoring, adverse event analysis |
| RS Respond | 4 | 13 | Incident management, analysis, reporting and communication, mitigation |
| RC Recover | 2 | 8 | Incident recovery plan execution, recovery communication |

- Each subcategory shows **NIST's outcome statement and implementation examples**, plus expected evidence and a self-assessment question.
- **Scope switch:** *Govern* (new in CSF 2.0) or *Identify, Protect, Detect, Respond, Recover*.
- **CSF attributes** on the dashboard (one chart each) and as explorer filters:
  - **change from CSF 1.1**: new in 2.0 (20), same ID as 1.1 (18) or reorganised (68)
  - **risk party**: NIST's own marking of first-party and third-party (supply chain) risk
  - **ISO/IEC 27001 theme**: the ISMS clauses or Annex A theme the subcategory links to
- **Organizational Profile:** CSF has no "shall" requirements. You choose the outcomes you target, so the portal speaks of *In Target Profile* and *Profile rationale* instead of a Statement of Applicability.
- **<img src="docs/icons/repeat.svg" width="16" height="16" alt=""> 1.1 → 2.0:** shows where every CSF 1.1 subcategory went in 2.0 (retained, incorporated or moved) and lists the 20 new subcategories. Search by a CSF 1.1 ID such as `PR.AC-1` to find its 2.0 home.
- **Links to ISO 27001:** each subcategory links to related ISO/IEC 27001:2022 clauses and Annex A controls (for example GV.SC-07 to 5.22 supplier monitoring). These links are indicative and are not NIST's official informative references. Every subcategory has its own link, such as `#/f/nistcsf/c:GV.SC-07`.
- **Risks** and **My assessment** work as they do for ISO 27001.

> The tab is built on NIST CSF 2.0 (CSWP 29). When NIST publishes an update, the transition view can map it in the same way.

---

## CSF Tools (NIST CSF)

The **<img src="docs/icons/briefcase-business.svg" width="16" height="16" alt=""> CSF Tools** sub-tab groups 26 tools by the six CSF functions, then **Improve** and the template library. They follow NIST's own approach: build a Current and a Target **Organizational Profile**, rate your **Tiers**, analyse the gaps and keep an action plan.

| Phase | Tools |
|---|---|
| **Govern** | <img src="docs/icons/clipboard-list.svg" width="16" height="16" alt=""> CSF 2.0 self-assessment (106 questions in 22 sections) · <img src="docs/icons/target.svg" width="16" height="16" alt=""> Organizational Profile (Current & Target) · Implementation Tiers · mission, stakeholders and dependencies · legal, regulatory and contractual requirements · risk appetite and tolerance · roles and resources · policies · oversight reviews and metrics · supplier and third-party register (C-SCRM) |
| **Identify** | Asset inventory · threats and threat intelligence · vulnerabilities and disclosures · cybersecurity risk register · changes and exceptions |
| **Protect** | Access reviews · awareness and training · backups and restore tests · platform security baselines · infrastructure resilience |
| **Detect** | Monitoring coverage and detection use cases |
| **Respond** | Incident register · incident and recovery communications |
| **Recover** | Plans, tests and exercises |
| **Improve** | Action plan and improvements |

- **Organizational Profile:** for each subcategory, choose whether it is in your Target Profile, write the rationale or target outcome, and set the **current** and **target Tier** (1 Partial, 2 Risk Informed, 3 Repeatable, 4 Adaptive). A **gap** marker shows where the current Tier is below the target, and the current Tier sets the subcategory's status. Export it as CSV, PDF or Excel.
- **Tiers:** rate how rigorous your cybersecurity risk governance, risk management and third-party risk management are.
- An incident or an exercise with open actions raises an entry in the **action plan** in one click. Every register supports add, edit, delete, search, CSV import and export, and a PDF report.

### NIST CSF template library

The **<img src="docs/icons/package.svg" width="16" height="16" alt=""> NIST CSF template library** is a documentation toolkit for a CSF programme. It has **91 templates**, all ready to download, and together they map to all 106 NIST CSF 2.0 subcategories. You find it in the CSF Tools tab and in the [Template library](#template-library) under *Information Security & Cyber*.

| Tier | Documents | Templates | Examples |
|---|---|---|---|
| **1** | Policies & Strategy | 5 | Cybersecurity Risk Management Strategy, Cybersecurity Policy, Supply Chain Risk Management Policy and Strategy, Vulnerability Disclosure Policy |
| **2** | Standards & Methodologies | 12 | Risk Appetite and Tolerance Statement, Cybersecurity Risk Assessment Methodology, Authentication Standard, Data Protection Standard |
| **3** | Procedures & Plans | 30 | Vulnerability Management Procedure, Asset Life-cycle and Secure Disposal Procedure, Incident Response Plan, Incident Recovery Plan |
| **4** | Records, Registers & Forms | 44 | Organizational Context Analysis, Business Impact Analysis, Roles and Responsibilities Matrix (RACI), Cybersecurity Performance Dashboard |

The 16 categories follow the CSF categories, from **GV.OC / GV.RM · Context & Risk Management Strategy** to **RC · Recover: Recovery & Communication**, plus **Profiles, Tiers & Assessment**. That category holds pre-filled workbooks:

- the **Organizational Profile workbook** (Current and Target) and the **Implementation Tiers assessment**
- the **self-assessment workbook** of all 106 subcategories
- the **CSF 1.1 → 2.0 transition map** and an indicative **CSF 2.0 → ISO/IEC 27001:2022 map**
- a **CSF implementation roadmap**

Every template carries a **template ID** (such as `CSF-DAT-003`), its type and tier, and the **CSF subcategories** it supports (search `PR.DS-11` to find the backup templates). Replace the `[placeholders]` with your organisation's details.

The full catalogue is in **[docs/nistcsf-template-library.md](docs/nistcsf-template-library.md)**.

---

## GDPR tab

The **<img src="docs/icons/flag-eu.svg" width="16" height="16" alt=""> GDPR** tab covers the **General Data Protection Regulation**, Regulation (EU) 2016/679. It has applied since 25 May 2018 to organisations established in the EU and to organisations elsewhere that offer goods or services to people in the EU or monitor their behaviour there.

![Animated walkthrough: the GDPR dashboard and attributes, a requirement with the text of the article and the official-text link, the breach register with its 72-hour deadline counting down and the GDPR template library](docs/animations/gdpr.webp)

- **60 requirements** that an organisation can be assessed against, in 16 sections and 6 chapters. Articles that address Member States, supervisory authorities or the EDPB are explained in the overview instead. Where one article holds separate duties, it is split, so each Art. 5(1) principle and Art. 28(1), (2) and (3) is its own requirement:

| Chapter | Sections | Requirements | What it covers |
|---|---|---|---|
| I General provisions | 1 | 3 | Material and territorial scope, definitions, controller or processor |
| II Principles | 4 | 14 | The Art. 5 principles and accountability, legal bases, consent, children, special category and criminal offence data, processing without identification |
| III Rights of the data subject | 4 | 11 | Transparency, information, access, rectification, erasure, restriction, notification of recipients, portability, objection, automated decisions |
| IV Controller and processor | 5 | 24 | Responsibility, privacy by design and by default, joint controllers, EU representative, processors, records of processing, cooperation, security, breach notification, DPIA and prior consultation, the DPO, codes and certification |
| V Transfers | 1 | 6 | General principle, adequacy, appropriate safeguards, binding corporate rules, foreign authority requests, derogations |
| IX Specific situations | 1 | 2 | Employment, research, archiving and statistics |

- Each requirement shows the **text of the article** (folded by default), a plain-language summary, **points to check** (such as each item a privacy notice must contain, or each term a processor contract must cover), implementation guidance, expected evidence, a gap question and a link to the article in the **official text** on EUR-Lex.
- **GDPR attributes** on the dashboard (one chart each) and as explorer filters:
  - **applies to**: controller, processor or both
  - **Art. 5 principles**: the principle the requirement serves
  - **documentation**: the kind of evidence it produces (records, policies, notices, assessments, contracts, registers, notifications)
  - **fine tier (Art. 83)**: up to €20 million or 4% (30 requirements), up to €10 million or 2% (24), or not listed (6)
- **Applicability:** decide which requirements apply to you (for example, no processors or no transfers) and why, with a maturity rating for each.
- **Links to ISO 27001 and ISO 42001:** each requirement links to related ISO/IEC 27001:2022 and ISO/IEC 42001:2023 clauses and controls, so you can reuse evidence. These links are indicative. Every requirement has its own link, such as `#/f/gdpr/c:Art.33(1)`.
- **Risks** and **My assessment** work as they do for ISO 27001.

> The tab follows the GDPR as it applies today. Regulation (EU) 2025/2518 adds procedural rules for cross-border cases from April 2027, and the European Commission's *Digital Omnibus* proposal of November 2025 would amend parts of the GDPR. Both are explained in the overview and will be added when they apply.

---

## GDPR Tools

The **<img src="docs/icons/briefcase-business.svg" width="16" height="16" alt=""> GDPR Tools** sub-tab groups 23 tools into seven areas, plus the template library. They cover the records and evidence the GDPR expects you to keep, and they follow how data protection authorities organise accountability work.

| Area | Tools |
|---|---|
| **Governance** | <img src="docs/icons/compass.svg" width="16" height="16" alt=""> GDPR gap assessment (60 questions in 16 sections) · <img src="docs/icons/circle-check.svg" width="16" height="16" alt=""> applicability and maturity · privacy roles and the DPO · policies and procedures · awareness and training · supervisory authority and government requests |
| **Records and lawful processing** | <img src="docs/icons/notebook.svg" width="16" height="16" alt=""> Record of processing activities (Art. 30) · legal bases and legitimate interests assessments · consent mechanisms · privacy notices · retention schedule |
| **Data subject rights** | <img src="docs/icons/mail.svg" width="16" height="16" alt=""> Data subject requests · automated decisions and profiling |
| **Risk, design and security** | DPIA register · privacy by design reviews · technical and organisational measures (Art. 32) · privacy risk register |
| **Processors and transfers** | Processors, sub-processors and joint controllers · international transfers and transfer impact assessments |
| **Breaches** | <img src="docs/icons/siren.svg" width="16" height="16" alt=""> Personal data breach register |
| **Monitor and improve** | Monitoring and audits · action plan |

- **Legal deadlines:** the data subject request register counts down **one month** from receipt, or three months when you record an extension (Art. 12(3)). The breach register counts down **72 hours** from the moment you became aware (Art. 33(1)), and shows *not required* for a breach unlikely to result in a risk. Each row shows the time left, *overdue*, *met* or *late*, and the summary counts overdue items. The deadlines are also in the CSV export and the PDF report.
- **Ready-made rows:** the record of processing, notices, retention schedule, roles, policies and security measures start with typical entries you can adapt.
- A breach or an audit finding raises an entry in the **action plan** in one click. Every register supports add, edit, delete, search, CSV import and export, and a PDF report.

### GDPR template library

The **<img src="docs/icons/package.svg" width="16" height="16" alt=""> GDPR template library** is a documentation toolkit for a privacy programme. It has **104 templates**, all ready to download, and together they map to all 60 GDPR requirements. You find it in the GDPR Tools tab and in the [Template library](#template-library) under *Data Protection & Privacy*.

| Tier | Documents | Templates | Examples |
|---|---|---|---|
| **1** | Policies | 11 | Data Protection Policy, Lawful Basis Policy, Records Retention Policy, Personal Data Breach Policy, International Data Transfer Policy |
| **2** | Standards, Methodologies & Notices | 15 | Consent Standard, Transparency Standard, Privacy Notice (Customers and Website), Employee Privacy Notice, DPO Charter |
| **3** | Procedures & Plans | 18 | Rights Request Handling Procedure, DPIA Procedure, Breach Response and Notification Procedure, Government Access Request Procedure |
| **4** | Records, Registers & Forms | 60 | Record of Processing Activities, Legitimate Interests Assessment, Data Protection Impact Assessment, Data Processing Agreement (Art. 28), Transfer Impact Assessment |

The 13 categories run from **Governance and accountability** to **Monitoring, audit and supervisory authorities**, plus **Programme and assessment**. That category holds pre-filled workbooks:

- the **gap assessment workbook** of all 60 requirements, with guidance and expected evidence
- the **applicability and maturity workbook**
- an indicative **map to ISO/IEC 27001:2022 and ISO/IEC 42001:2023**
- a **GDPR implementation roadmap**

Every template carries a **template ID** (such as `GDPR-VEN-003`), its type and tier, and the **GDPR articles** it supports (search `Art.28` to find the processor templates). Replace the `[placeholders]` with your organisation's details, and have privacy notices and contracts reviewed by legal counsel before use.

The full catalogue is in **[docs/gdpr-template-library.md](docs/gdpr-template-library.md)**.

---

## UAE PDPL tab

The **<img src="docs/icons/lock-keyhole.svg" width="16" height="16" alt=""> UAE PDPL** tab covers the UAE **Federal Decree-Law No. 45 of 2021 on the Protection of Personal Data**. It has been in force since 2 January 2022 and applies to processing of personal data of people who live or have a place of business in the UAE, and to controllers and processors in the UAE. It does not apply where another law already governs the data, such as government data, health and banking data under their own laws, and free zones with their own data protection law (DIFC, ADGM).

![Animated walkthrough: the UAE PDPL dashboard and attributes, a requirement with the text of the article and its points to check, the rights request register with its 30-day internal target counting down and the UAE PDPL template library](docs/animations/uaepdpl.webp)

- **65 requirements** that an organisation can be assessed against, in 14 sections and 7 areas. Articles that only define terms, give powers to the Cabinet or bring the law into force are explained in the overview instead. Where one article holds separate duties, it is split, so each Art. 5 control and each processor duty in Art. 8 is its own requirement:

| Area | Sections | Requirements | What it covers |
|---|---|---|---|
| Scope | 1 | 3 | Who and what the law applies to, exclusions, cases where the Office may exempt |
| Lawful processing | 2 | 10 | The 11 cases where consent is not needed (Art. 4), conditions for consent (Art. 6), the seven processing controls (Art. 5) |
| Controller and processor | 4 | 25 | Controller duties, processor duties, breach reporting, the data protection officer |
| Rights of the data subject | 3 | 15 | Information, portability, correction and erasure, restriction, stopping processing, automated decisions, complaints |
| Security and impact assessment | 2 | 7 | Security of processing, impact assessments |
| Cross-border transfers | 1 | 2 | Transfers to countries with adequate protection, and transfers without it |
| The Office and transition | 1 | 3 | Grievances against the Office's decisions, the regularisation period |

- Each requirement shows the **text of the article** (folded by default) in the hub's English working translation of the authentic Arabic text, a plain-language summary, **points to check** (such as the six items a breach report to the Office must contain), implementation guidance, expected evidence, a gap question and a link to the law on the official UAE Legislation portal.
- **UAE PDPL attributes** on the dashboard (one chart each) and as explorer filters:
  - **role**: controller, processor or both
  - **Art. 5 controls**: the processing control the requirement serves
  - **documentation**: the kind of evidence it produces
  - **compared with the GDPR**: close to the GDPR (47), different (11), narrower (3) or no direct equivalent (4)
  - **Executive Regulations**: set out in the Decree-Law (56) or with details left to the Executive Regulations (9)
- **Applicability:** decide which requirements apply to you and why, with a maturity rating for each.
- **Links to the GDPR and ISO 27001:** each requirement links to the related GDPR articles and ISO/IEC 27001:2022 controls, so an organisation that already works to the GDPR can see what carries over. These links are indicative. Every requirement has its own link, such as `#/f/uaepdpl/c:Art.9(1)`.
- **Risks** and **My assessment** work as they do for ISO 27001.

> The Executive Regulations (Art. 28) and the Cabinet decision on violations and penalties (Art. 26) had not been issued when the tab was built (December 2026). The overview explains what they will settle, and the tab will be updated when they are issued. The English text is the hub's working translation; the Arabic text is the authentic version.

---

## UAE PDPL Tools

The **<img src="docs/icons/briefcase-business.svg" width="16" height="16" alt=""> UAE PDPL Tools** sub-tab groups 24 tools into seven areas, plus the template library. They cover the records and evidence the Decree-Law expects you to keep, and they share their structure with the GDPR Tools, so one organisation can run both.

| Area | Tools |
|---|---|
| **Governance** | <img src="docs/icons/compass.svg" width="16" height="16" alt=""> UAE PDPL gap assessment (65 questions in 14 sections) · <img src="docs/icons/circle-check.svg" width="16" height="16" alt=""> applicability and maturity · scope (entities, free zones, sector laws) · privacy roles and the DPO · policies and procedures · awareness and training · the UAE Data Office and grievances |
| **Records and lawful processing** | <img src="docs/icons/notebook.svg" width="16" height="16" alt=""> Record of personal data (Art. 7(4), 8(7)) · processing grounds (Art. 4) and purpose checks · consent mechanisms · privacy notices · retention schedule |
| **Data subject rights** | <img src="docs/icons/mail.svg" width="16" height="16" alt=""> Rights requests · automated decisions and profiling (Art. 18) |
| **Risk, design and security** | Impact assessment register (Art. 21) · privacy by design reviews · security measures (Art. 20) · privacy risk register |
| **Processors and transfers** | Processors and sub-processors (Art. 8) · cross-border transfers (Art. 22, 23) |
| **Breaches** | <img src="docs/icons/siren.svg" width="16" height="16" alt=""> Personal data breach register |
| **Monitor and improve** | Monitoring and audits · Executive Regulations readiness · action plan |

- **Deadlines:** the Decree-Law does not yet set a response time for rights requests or a period for reporting a breach; it leaves them to the Executive Regulations. Until they are issued, the registers use **internal targets** you can change: **30 days** from receipt for a rights request, and **72 hours** from awareness for reporting a breach to the UAE Data Office, shown as *not required* when the breach has no effect on privacy. The grievance register counts down the **30 days** to challenge a decision of the Office (Art. 25), which the law does set. Each row shows the time left, *overdue*, *met* or *late*.
- **Executive Regulations readiness** lists the topics the Regulations will settle (breach periods, DPO thresholds, transfer conditions, penalties and others) so you can track them and update your programme when they are issued.
- A breach or an audit finding raises an entry in the **action plan** in one click. Every register supports add, edit, delete, search, CSV import and export, and a PDF report.

### UAE PDPL template library

The **<img src="docs/icons/package.svg" width="16" height="16" alt=""> UAE PDPL template library** is a documentation toolkit for a privacy programme under the Decree-Law. It has **96 templates**, all ready to download, and together they map to all 65 requirements. You find it in the UAE PDPL Tools tab and in the [Template library](#template-library) under *Data Protection & Privacy*.

| Tier | Documents | Templates | Examples |
|---|---|---|---|
| **1** | Policies | 9 | Personal Data Protection Policy, Lawful Processing and Consent Policy, Personal Data Breach Policy, Cross-Border Transfer Policy |
| **2** | Standards, Methodologies & Charters | 8 | Privacy Governance Framework, DPO Charter and Terms of Reference, Consent Standard, Technical and Organisational Measures Standard |
| **3** | Procedures & Plans | 18 | Rights Request Handling Procedure, Breach Response and Reporting Procedure, Impact Assessment Procedure |
| **4** | Records, Registers, Notices & Forms | 61 | Record of Personal Data, Privacy Notice (Customers and Website), Data Processing Agreement, Breach Report to the UAE Data Office |

The 12 categories run from **Governance and the data protection officer** to **Monitoring, the Office and complaints**, plus **Programme and assessment**. That category holds pre-filled workbooks:

- the **gap assessment workbook** of all 65 requirements, with guidance and expected evidence
- the **applicability and maturity workbook**
- an indicative **map to the GDPR and ISO/IEC 27001:2022**
- an **Executive Regulations readiness tracker**
- a **GDPR-to-PDPL delta checklist** for organisations that already comply with the GDPR

Every template carries a **template ID** (such as `PDPL-TRF-001`), its type and tier, and the **PDPL articles** it supports (search `Art.22` to find the transfer templates). Replace the `[placeholders]` with your organisation's details, and have privacy notices and contracts reviewed by UAE legal counsel before use.

The full catalogue is in **[docs/uaepdpl-template-library.md](docs/uaepdpl-template-library.md)**.

---

## ADHICS tab

The **<img src="docs/icons/hospital.svg" width="16" height="16" alt=""> ADHICS** tab covers the **Abu Dhabi Healthcare Information and Cyber Security Standard, version 2** (DOH/SD/ICSO/ADHICS/V2/2024), issued by the Department of Health – Abu Dhabi (DoH) under its AAMEN programme and in effect since August 2024. It applies to healthcare entities licensed by DoH and to the service providers that support them.

![Animated walkthrough: the ADHICS dashboard and control attributes, a control with the DoH control demands and its checklist, the incident register with its DoH notification deadline and the ADHICS template library](docs/animations/adhics.webp)

- **147 items** in 12 domains: the 16 governance requirements of **Section A** (programme, roles, risk, classification, control categories, compliance and audit) and the **131 controls** of **Section B**, with their **585 control demands**:

| Domain | Controls | Domain | Controls |
|---|---|---|---|
| Governance and framework (Section A) | 16 | Data Privacy and Protection | 9 |
| Human Resource Security | 12 | Cloud Security | 2 |
| Asset Management | 19 | Third Party Security | 4 |
| Physical and Environmental Security | 12 | Information Systems Acquisition, Development and Maintenance | 13 |
| Access Control | 16 | Information Security Incident Management | 7 |
| Communications and Operations Management | 33 | Information Systems Continuity Management | 4 |

- Each control shows the **DoH control demands** (folded by default, quoted with attribution), a checklist of the demands to check, implementation guidance, expected evidence, a gap question and a link to the standard.
- **ADHICS attributes** on the dashboard (one chart each) and as explorer filters:
  - **control category**: Basic (58), Transitional (40), Advanced (33), plus Service Provider (70 controls), as in Appendix 1 of the standard
  - **control type**: governance, policy, physical, technical or process
  - **healthcare specifics**: patient health information, Malaffi, medical devices, reporting to DoH, keeping data in the UAE
- **Priority** follows the category: Basic controls and Section A are P1, Transitional P2 and Advanced P3.
- **Statement of Applicability**, with the business justification DoH expects for any control you leave out.
- **Links:** each control links to the UAE IA Regulation controls that DoH maps it to in Appendix 2 of the standard, and, as indicative links, to ISO/IEC 27001:2022 and (for the privacy controls) the UAE PDPL. Every control has its own link, such as `#/f/adhics/c:CO 9.2`.
- **Risks** and **My assessment** work as they do for ISO 27001.

> ADHICS is © Department of Health – Abu Dhabi. The control demands are quoted so they can be assessed; the guidance, evidence, tools and templates are the hub's own work. The official standard, its Implementation Guideline and DoH's forms prevail. The overview tab links to all of them.

---

## ADHICS Tools

The **<img src="docs/icons/briefcase-business.svg" width="16" height="16" alt=""> ADHICS Tools** sub-tab groups 33 tools into six areas, plus the official DoH resources and the template library.

| Area | Tools |
|---|---|
| **Governance and DoH** | <img src="docs/icons/compass.svg" width="16" height="16" alt=""> ADHICS gap assessment (147 questions in 51 sections) · <img src="docs/icons/circle-check.svg" width="16" height="16" alt=""> Statement of Applicability · <img src="docs/icons/hospital.svg" width="16" height="16" alt=""> control category wizard · ISGC, HIIP Workgroup and CISO meetings · governance roles · compliance reports to DoH · policies (the DoH baseline set) · legal and compliance register · awareness and training |
| **Assets and access** | Information asset inventory · medical devices and IoMT · asset disposal · joiners, movers and leavers · access requests and reviews · secure areas, keys and visitors |
| **Operations** | Change requests · technical security measures · information exchange, Malaffi and media · backups and restore tests · vulnerabilities and patches · cloud and hosting |
| **Privacy and third parties** | Data processing inventory · data privacy impact assessments · consent and data subject requests · third parties and supply chain |
| **Incidents and continuity** | <img src="docs/icons/siren.svg" width="16" height="16" alt=""> Incident register (DoH notification matrix) · data breaches (DoH Data Breach Form) · security violations · business impact analysis and continuity tests |
| **Monitor and improve** | Risk register · audits and DoH findings · information security KPIs · action plan and roadmap |

- **Control category wizard:** answer a few questions about the entity (facility type, size, services, whether you serve other entities) to see which categories apply and when they take effect, then mark the other controls *not applicable* in one click.
- **Clocks:** the incident register counts down the time to notify the Abu Dhabi Health SOC under DoH's *Incident Notification Matrix*, with a **different clock for each priority** (P1 near real time, P2 1 hour, P3 2 hours, P4 24 hours from acknowledgement). The data breach register counts down the **72 hours** to send the Data Breach Form to DoH. Each row shows the time left, *overdue*, *met* or *late*.
- **Backups and cloud** track DoH **Circular 191/2026** (no reliance on a single cloud provider and an on-site physical backup, mandatory from 1 January 2027).
- Technical measures, backups, continuity tests and audit findings raise an entry in the **action plan** in one click. Every register supports add, edit, delete, search, CSV import and export, and a PDF report.

### ADHICS template library

The **<img src="docs/icons/package.svg" width="16" height="16" alt=""> ADHICS template library** is a documentation toolkit for an ADHICS programme. It has **129 templates**, all ready to download, and together they map to all 147 items. You find it in the ADHICS Tools tab and in the [Template library](#template-library) under *Sector-Specific Security*.

| Tier | Documents | Templates | Examples |
|---|---|---|---|
| **1** | Policies | 22 | Information Security High-Level Policy and the DoH baseline topic policies, such as the Acceptable Usage, BYOD and Clear Desk and Clear Screen policies |
| **2** | Standards, Methodologies & Charters | 18 | ADHICS Governance Framework, ISGC Terms of Reference, HIIP Workgroup Charter, Teleworking and Telehealth Security Standard |
| **3** | Procedures & Plans | 23 | ADHICS Control Adoption Roadmap, Background Verification Procedure, Medical Device Security Procedure, Incident Response Procedure |
| **4** | Records, Registers & Forms | 66 | CISO Role Description and Appointment, Medical Device Inventory and Risk Log, Quarterly Progress and Compliance Report to DoH |

The 15 categories run from **Governance and programme** to **Information systems continuity**, plus **Programme and assessment**. That category holds:

- the **gap assessment workbook** of all 147 items, with the control category and DoH demands
- a map to the **UAE IA Regulation** and ISO/IEC 27001:2022
- an implementation roadmap
- a document checklist

Every template carries a **template ID** (such as `ADH-PRV-007`), its type and tier, and the **ADHICS controls** it supports (search `DP 1.7` to find the breach templates). Replace the `[placeholders]` with your entity's details. Where DoH publishes its own form, such as the Data Breach Form, use the DoH form.

The full catalogue is in **[docs/adhics-template-library.md](docs/adhics-template-library.md)**.

---

## SOC 2 tab

The **<img src="docs/icons/circle-check.svg" width="16" height="16" alt=""> SOC 2** tab covers the **AICPA 2017 Trust Services Criteria (with Revised Points of Focus – 2022)**, the criteria a service auditor uses in a SOC 2® examination of a service organisation's controls. Use it to scope the examination, check readiness and keep the evidence the auditor samples.

![Animated walkthrough: the SOC 2 dashboard and criteria attributes, a criterion with its statement and points of focus, the scoping wizard choosing the categories and the report type, the control matrix and the SOC 2 template library](docs/animations/soc2.webp)

- **61 criteria** in five trust services categories:

| Category | Criteria | Category | Criteria |
|---|---|---|---|
| Security: common criteria CC1–CC9 | 33 | Processing Integrity (PI1) | 5 |
| Availability (A1) | 3 | Privacy (P1–P8) | 18 |
| Confidentiality (C1) | 2 | | |

- The common criteria follow the five COSO components: control environment (CC1), information and communication (CC2), risk assessment (CC3), monitoring (CC4) and control activities (CC5), plus logical and physical access (CC6), system operations (CC7), change management (CC8) and risk mitigation (CC9).
- Each criterion shows the **AICPA criterion statement** (folded by default, quoted with attribution) and its **points of focus to consider**, 325 in all, listed by title and flagged where they are new or reworded in 2022. Points of focus help you design controls; they are not separate requirements.
- It also adds implementation guidance, expected evidence and a readiness question.
- **SOC 2 attributes** on the dashboard (one chart each) and as explorer filters:
  - **trust services category**
  - **COSO component** and **COSO principle**
  - **control type**
  - **2022 points of focus**: added or reworded, unchanged, or checked against the 2017 edition
- **Priority** follows the category: Security P1, Availability and Confidentiality P2, Processing Integrity and Privacy P3.
- **Criteria in scope** replaces the Statement of Applicability, with a scoping rationale for each criterion.
- **Links:** indicative links from each criterion to ISO/IEC 27001:2022, NIST CSF 2.0 and the GDPR. Every criterion has its own link, such as `#/f/soc2/c:CC6.1`.
- The **overview** explains Type 1 and Type 2 reports, the contents of a SOC 2 report, SOC 3, subservice organisations (carve-out or inclusive) and complementary user entity controls (CUECs). It also notes the **proposed 2027 criteria**: the AICPA issued exposure drafts on 16 November 2026, and until final criteria take effect examinations use the 2017 criteria, as this tab does.
- **Risks** and **My assessment** work as they do for ISO 27001.

> The Trust Services Criteria are © AICPA, and SOC 2® is a registered trademark of the AICPA. Criterion statements are quoted with attribution so they can be assessed, and points of focus are listed by title only. The guidance, evidence, mappings, tools and templates are the hub's own work. The official criteria prevail, and your service auditor decides what evidence is enough.

---

## SOC 2 Tools

The **<img src="docs/icons/briefcase-business.svg" width="16" height="16" alt=""> SOC 2 Tools** sub-tab groups 36 tools into nine areas, plus the official AICPA resources and the template library.

| Area | Tools |
|---|---|
| **Scope and readiness** | <img src="docs/icons/target.svg" width="16" height="16" alt=""> SOC 2 scoping wizard · <img src="docs/icons/compass.svg" width="16" height="16" alt=""> readiness assessment (61 questions) · <img src="docs/icons/circle-check.svg" width="16" height="16" alt=""> criteria in scope · system description (DC 200) |
| **Examination** | Control matrix · evidence requests (PBC list) · Type 2 test samples · exceptions and management responses · complementary user entity controls (CUECs) · subservice organisations and CSOCs · SOC reports, assertions and bridge letters |
| **Control environment** | Board and governance meetings · policies and procedures · security awareness and training · joiners, movers and leavers |
| **Security operations** | System inventory · access requests and reviews · physical access · change management · vulnerabilities and penetration tests · security monitoring and alerts · <img src="docs/icons/siren.svg" width="16" height="16" alt=""> security incidents |
| **Availability** | Backups and recovery tests · capacity and availability |
| **Vendors** | Vendors and business partners |
| **Confidentiality and processing integrity** | Confidential information and disposal · processing integrity checks and errors |
| **Privacy** | Personal information inventory · data subject requests · disclosures and breaches · privacy and security complaints |
| **Risk, monitoring and improvement** | Risk assessment · internal audits and evaluations · control KPIs · <img src="docs/icons/telescope.svg" width="16" height="16" alt=""> TSC update watch · readiness action plan |

- **Scoping wizard:** Security is always in. Answer one question for each other category, then whether this is the first report and whether you rely on other service organisations. You get:
  - the categories in scope and the number of criteria
  - Type 1 first or a Type 2 period
  - how to treat subservice organisations (carve-out or inclusive)

  One click marks the criteria outside the scope as *out of scope*.
- **System description:** the description items of DC 200 (services, commitments, components, boundaries, incidents, CUECs, subservice organisations, criteria not relevant, changes), ready to draft and track.
- **Clocks:** the criteria set no deadlines, so the registers count down **internal targets** you can change:
  - incidents: contain by severity (Critical 4 hours, High 24 hours, Medium 72 hours, Low 7 days)
  - evidence requests: answered within 14 days
  - data subject requests: answered within 30 days
  - breaches: notified within 72 hours (authorised disclosures are not on the clock)
  - subservice organisations: the next SOC report is due 12 months after their period ends

  Each row shows the time left, *overdue*, *met* or *late*.
- The control matrix, test samples, exceptions, access reviews, vulnerabilities, backups, capacity, processing errors and audit findings raise an entry in the **action plan** in one click. Every register supports add, edit, delete, search, CSV import and export, and a PDF report.

### SOC 2 template library

The **<img src="docs/icons/package.svg" width="16" height="16" alt=""> SOC 2 template library** is a documentation toolkit for a SOC 2 programme. It has **132 templates**, all ready to download, and together they map to all 61 criteria. You find it in the SOC 2 Tools tab and in the [Template library](#template-library) under *Cloud & Service Assurance*.

| Tier | Documents | Templates | Examples |
|---|---|---|---|
| **1** | Policies | 15 | Information Security Policy, Code of Conduct, Access Control Policy, Incident Response Policy, and the System Description (DC 200) |
| **2** | Standards, Statements & Charters | 20 | Board / Audit Committee Charter, Encryption and Key Management Standard, Management's Assertion (draft), Bridge (Gap) Letter |
| **3** | Procedures & Plans | 22 | User Access Provisioning and De-provisioning Procedure, Incident Response Plan, Background Check Procedure |
| **4** | Records, Registers & Forms | 75 | SOC 2 Control Matrix, Evidence Request List (PBC), Type 2 Sample Testing Worksheet, CUEC list, access review records |

The 17 categories run from **Governance and control environment** to **Privacy**, plus:

- **SOC 2 report and audit:** a scoping memo, the system description, management's assertion, the control matrix, the PBC list, test and exception worksheets, CUEC and subservice registers, a bridge letter, a service auditor selection checklist and a readiness report
- **Programme and assessment:** a readiness workbook of all 61 criteria, a checklist of all 325 points of focus, a map to ISO/IEC 27001:2022, NIST CSF 2.0 and the GDPR, a roadmap and a scoping workbook

Every template carries a **template ID** (such as `SOC-AUD-004`), its type and tier, and the **criteria** it supports (search `CC6.1` to find the access templates). Replace the `[placeholders]` with your organisation's details.

The full catalogue is in **[docs/soc2-template-library.md](docs/soc2-template-library.md)**.

---

## HIPAA tab

The **<img src="docs/icons/stethoscope.svg" width="16" height="16" alt=""> HIPAA** tab covers the **HIPAA Privacy, Security and Breach Notification Rules** (45 CFR Parts 160 and 164), the US rules for protected health information (PHI) that apply to health plans, health care clearinghouses, health care providers that bill electronically, and their business associates. They are enforced by the HHS Office for Civil Rights (OCR).

![Animated walkthrough: the HIPAA dashboard and requirement attributes, a requirement with its 45 CFR text and the 2026 Privacy Rule changes, the applicability wizard, the breach register on the 60-day clock and the HIPAA template library](docs/animations/hipaa.webp)

- **121 requirements** under 46 standards in 11 groups:

| Rule | Groups | Requirements |
|---|---|---|
| General provisions | Applicability, hybrid entities, preemption of state law, cooperation with HHS | 4 |
| Security Rule (Subpart C) | General rules, administrative, physical and technical safeguards, organizational requirements, documentation | 52 |
| Breach Notification Rule (Subpart D) | Risk assessment, notice to individuals, the media and HHS, business associates, law enforcement delay | 9 |
| Privacy Rule (Subpart E) | Uses and disclosures, notice and individual rights, administrative requirements | 56 |

- Security Rule implementation specifications are requirements of their own: **72** standards, **27** required and **22** addressable specifications. For an addressable one you record whether you implemented it, used an equivalent measure, or found it not reasonable and appropriate (§ 164.306(d)).
- Each requirement shows the **regulation text** from eCFR (folded by default, with a link to the paragraph), plus implementation guidance, expected evidence and a readiness question.
- **2026 Privacy Rule** (91 FR 74848): published on 19 November 2026, in force on 19 January 2027, and compliance is required by **19 July 2027**. Where it changes a requirement, the new text is shown below the current text. Among the changes:
  - access requests: 15 calendar days instead of 30, with one 30-day extension;
  - a fee schedule for copies, and free access through internet-based methods;
  - a revised notice of privacy practices with no written acknowledgment;
  - disclosures for care coordination and to social services;
  - a transition period for business associate agreements, ending on 18 January 2028 at the latest.
- **Rule changes tracked:** the January 2025 **Security Rule proposals** (90 FR 898) are tagged *proposed, not final*. Most of the 2024 reproductive health care rule was struck down by a federal court in 2025; the tab shows the text in force before it.
- **HIPAA attributes** on the dashboard (one chart each) and as explorer filters:
  - **rule**
  - **standard or implementation specification** (required or addressable)
  - **applies to** (covered entities, business associates, or one kind of covered entity)
  - **documentation** needed
  - **2025–2027 rulemaking**
- **Applicability** replaces the Statement of Applicability, with a justification for each requirement.
- **Links:** indicative links from each requirement to ISO/IEC 27001:2022, NIST CSF 2.0 and the GDPR. Every requirement has its own link, such as `#/f/hipaa/c:164.524(b)`.
- The **overview** explains who must comply, required and addressable specifications, the breach clocks, what is changing in 2025–2027 and the civil money penalty tiers.
- **Risks** and **My assessment** work as they do for ISO 27001.

> The CFR and Federal Register text is a US government work in the public domain. The guidance, evidence, mappings, tools and templates are the hub's own work and are not legal advice. The official text prevails.

---

## HIPAA Tools

The **<img src="docs/icons/briefcase-business.svg" width="16" height="16" alt=""> HIPAA Tools** sub-tab groups 28 tools into seven areas, plus official resources and the template library.

| Area | Tools |
|---|---|
| **Applicability and readiness** | <img src="docs/icons/target.svg" width="16" height="16" alt=""> HIPAA applicability wizard · <img src="docs/icons/compass.svg" width="16" height="16" alt=""> readiness assessment (121 questions) · <img src="docs/icons/circle-check.svg" width="16" height="16" alt=""> applicability of HIPAA requirements |
| **Security Rule** | Security risk analysis · ePHI systems and asset inventory · addressable specification decisions · access authorization and reviews · information system activity reviews · facility, workstations and devices · technical safeguards · contingency plan backups and tests · <img src="docs/icons/siren.svg" width="16" height="16" alt=""> security incident log |
| **Breach notification** | <img src="docs/icons/octagon-x.svg" width="16" height="16" alt=""> breaches of unsecured PHI · breaches under 500: annual HHS report |
| **Privacy Rule** | <img src="docs/icons/hand.svg" width="16" height="16" alt=""> individual rights requests · accounting of disclosures log · authorizations and disclosure decisions · notice of privacy practices · privacy complaints |
| **Business associates** | Business associates and agreements |
| **Officials, policies and workforce** | Security and privacy officials · policies and procedures · training and awareness · workforce sanctions |
| **Evaluation and improvement** | Evaluations and audits · OCR investigations and compliance reviews · <img src="docs/icons/telescope.svg" width="16" height="16" alt=""> HIPAA Rules update watch · remediation plan |

- **Applicability wizard:** answer whether you are a health plan, a health care provider, a clearinghouse or a business associate (or both), whether you are a hybrid entity, and whether your business associate agreements predate 19 November 2026. You get:
  - the requirements that apply, and one click marks the others *not applicable*
  - the dates to plan for, such as the 19 July 2027 compliance date
  - what the business associate agreement transition means for you
- **Clocks** set by the rules, each with the section that sets it:
  - breaches: notify individuals within **60 days** of discovery (§ 164.404); the clock is off when the risk assessment finds a low probability of compromise
  - breaches under 500: report to HHS within 60 days after the end of the calendar year (§ 164.408)
  - access: **30 days**, or **15 days** for requests from 19 July 2027, with one 30-day extension (§ 164.524)
  - amendment and accounting of disclosures: 60 days, with one 30-day extension (§ 164.526, § 164.528)
  - security incidents: internal containment targets by severity, as the rules set none

  Each row shows the time left, *overdue*, *met* or *late*.
- The addressable decisions register lists all 22 addressable specifications, and the update watch lists the 2026 Privacy Rule, the Security Rule proposals and the 2025 court decision.
- Activity reviews, technical safeguards, contingency tests and evaluations raise an entry in the **remediation plan** in one click. Every register supports add, edit, delete, search, CSV import and export, and a PDF report.

### HIPAA template library

The **<img src="docs/icons/package.svg" width="16" height="16" alt=""> HIPAA template library** is a documentation toolkit for a HIPAA programme. It has **113 templates**, all ready to download, and together they map to all 121 requirements. You find it in the HIPAA Tools tab and in the [Template library](#template-library) under *Data Protection & Privacy*.

| Tier | Documents | Templates | Examples |
|---|---|---|---|
| **1** | Policies | 9 | HIPAA Compliance Policy, Information Security Policy, Privacy Policy, Sanction Policy |
| **2** | Standards, Methodologies & Statements | 11 | Security Risk Analysis Methodology, Encryption Standard, Business Associate Agreement, Notice of Privacy Practices, Fee Schedule for Copies of PHI |
| **3** | Procedures & Plans | 34 | Risk Management Plan, Security Incident Response Plan, Breach Notification Procedure, Individual Rights Request Procedure |
| **4** | Records, Registers & Forms | 59 | Covered Entity and Business Associate Determination, Security Risk Register, Breach Risk Assessment Form (Four Factors), Accounting of Disclosures Log |

The 13 categories run from **Governance and compliance programme** to **Evaluation, audit and OCR**, plus:

- **Business associates:** the agreement, a clause checklist, the inventory, the breach report to the covered entity, group health plan documents and a data use agreement
- **Programme and assessment:** a readiness workbook of all 121 requirements, an applicability workbook, a map to ISO/IEC 27001:2022, NIST CSF 2.0 and the GDPR, a 2026 Privacy Rule change plan, a roadmap and a document checklist

Every template carries a **template ID** (such as `HIP-BAM-003`), its type and tier, and the **requirements** it supports (search `164.524` to find the access templates). Replace the `[placeholders]` with your organisation's details and have the documents reviewed by counsel.

The full catalogue is in **[docs/hipaa-template-library.md](docs/hipaa-template-library.md)**.

---

## India DPDPA tab

The **<img src="docs/icons/flag-in.svg" width="16" height="16" alt=""> India DPDPA** tab covers India's **Digital Personal Data Protection Act, 2023** (Act No. 22 of 2023) and the **Digital Personal Data Protection Rules, 2025** (G.S.R. 846(E), notified on 13 November 2025), with the corrigenda of December 2025 and the Removal of Difficulties Order, 2026. The Act applies to digital personal data processed in India, and to processing outside India in connection with offering goods or services to people in India. The Rules come into force in three phases: the Data Protection Board on 13 November 2025, Consent Manager registration on 13 November 2026, and **every other duty of a Data Fiduciary from 13 May 2027**.

![Animated walkthrough: the India DPDPA dashboard, a requirement with the Gazette text of the rule and its points to check, the applicability and role wizard, the breach register with its 72-hour clock and the DPDPA template library](docs/animations/dpdpa.webp)

- **72 requirements** that an organisation can be assessed against, in 18 sections and 12 areas. Each section of the Act is merged with the rule that prescribes it (for example s.8(6) with rule 7), and a provision that holds separate duties is split, so each of the seven security safeguards of rule 6 is its own requirement. Sections that only bind the Government, the Board or the Appellate Tribunal are explained in the overview instead:

| Area | Requirements | What it covers |
|---|---|---|
| Governance and accountability | 8 | Responsibility for compliance, technical and organisational measures, proof of consent, the published contact, and programme measures (inventory, training, privacy by design, AI) |
| Scope and lawful grounds | 9 | Where the Act applies, exemptions, lawful purpose, purpose limitation and the legitimate uses of s.7 |
| Notice and consent | 7 | The rule 3 notice, notice for earlier consents, languages, valid consent, withdrawal and Consent Managers |
| Rights and grievances | 7 | Published means, access, correction, erasure, nomination, and grievances within the published period |
| Security safeguards | 8 | Reasonable security safeguards and the seven measures of rule 6 |
| Personal data breach | 4 | Notice to each affected person, immediate intimation to the Board, the 72-hour report and the response plan |
| Accuracy, retention and erasure | 5 | Accuracy, erasure, the three-year rule for large platforms with 48 hours' notice, one-year log retention |
| Processors, transfers and government requests | 6 | Processor contracts and oversight, transfers outside India, calls for information, blocking |
| Children and persons with disability | 5 | Verifiable consent of a parent or guardian, no tracking or targeted advertising, Fourth Schedule exemptions |
| Significant Data Fiduciary | 7 | DPO in India, independent data auditor, annual DPIA and data audit, algorithmic due diligence, localisation |
| The Board, appeals and Data Principal duties | 4 | Board inquiries, voluntary undertakings, appeals to TDSAT, the duties of Data Principals |
| Consent Managers | 2 | Registration conditions and obligations |

- Each requirement shows the **text of the section and the rule** (folded by default) as published in the Gazette of India, a plain-language summary, **points to check** (such as the six items of the 72-hour report to the Board), implementation guidance, expected evidence, a gap question and a link to the official text.
- **DPDPA attributes** on the dashboard and as explorer filters:
  - **applies to**: every Data Fiduciary (51), Significant Data Fiduciaries (7), children's or guardians' data (5), and smaller groups such as large platforms, the State, transfers outside India, AI systems and Consent Managers
  - **in force**: the commencement phase
  - **penalty (Schedule)**: the item of the Schedule that usually applies, from up to ₹250 crore for security safeguards to up to ₹50 crore for any other provision
  - **basis**: the Act (31), the Rules (16), both (18), or good practice supporting the Act (7)
  - **documentation**: the kind of evidence it produces
  - **compared with the GDPR**: close (20), stricter or more specific (13), different (13), narrower (4) or no direct equivalent (22)
- **Applicability:** decide which requirements apply to you and why, with a maturity rating for each. The applicability wizard in the Tools does most of this in a few clicks.
- **Links to other frameworks:** each requirement links to the related GDPR and UAE PDPL articles, ISO/IEC 27001:2022 controls and, for AI, ISO/IEC 42001 controls. These links are indicative. Every requirement has its own link, such as `#/f/dpdpa/c:R.7(2)(b)`.
- **Risks** and **My assessment** work as they do for ISO 27001.

> When the tab was built (December 2026), no Significant Data Fiduciary, restricted country or list of data to be localised had been notified, and the Board's members had not been appointed. The *Commencement and Rules watch* tool tracks these. The Gazette text prevails over the text shown.

---

## DPDPA Tools

The **<img src="docs/icons/briefcase-business.svg" width="16" height="16" alt=""> DPDPA Tools** sub-tab groups 31 tools into seven areas, plus the template library and official resources. They share their structure with the GDPR and UAE PDPL Tools, so one organisation can run them side by side.

| Area | Tools |
|---|---|
| **Governance** | <img src="docs/icons/target.svg" width="16" height="16" alt=""> applicability and role wizard · <img src="docs/icons/compass.svg" width="16" height="16" alt=""> gap and maturity assessment (72 questions on a 0–4 scale) · <img src="docs/icons/circle-check.svg" width="16" height="16" alt=""> applicability and maturity · roles, the DPO and the published contact · policies and procedures · training and awareness |
| **Records and lawful processing** | <img src="docs/icons/notebook.svg" width="16" height="16" alt=""> personal data inventory · grounds and legitimate uses (s.4, 7) · notices (rule 3) · consent and withdrawal · retention schedule · three-year inactivity erasure (rule 8) |
| **Data Principals** | <img src="docs/icons/mail.svg" width="16" height="16" alt=""> rights requests · grievances (rule 14(3)) · children and guardians: verifiable consent |
| **Security and risk** | Security safeguards (rule 6) · privacy by design and AI reviews · privacy risk register · Significant Data Fiduciary cycle (rule 13) |
| **Processors and transfers** | Data Processors · transfers outside India (s.16) · Government calls for information (rule 23) |
| **Breaches** | <img src="docs/icons/siren.svg" width="16" height="16" alt=""> Personal data breach register (rule 7) |
| **Oversight and improvement** | Data Protection Board matters · Consent Manager obligations · monitoring and audits · <img src="docs/icons/telescope.svg" width="16" height="16" alt=""> commencement and Rules watch · penalty exposure · action plan |

- **Applicability and role wizard:** answer whether the Act applies, whether you are a Data Fiduciary or only a Data Processor, and whether you are (or may be) a Significant Data Fiduciary, process children's data, run a large e-commerce, gaming or social media platform, provide State services, transfer data outside India, use AI or work with Consent Managers. The wizard shows what follows for each answer, and one click marks the requirements that do not apply as *not applicable*.
- **Gap and maturity assessment:** one question for each requirement, rated from **0 · Not in place** to **4 · Measured and improved**, with a readiness score for 13 May 2027, a score for each area, and a count of answers at each level. Each answer is colour-coded from red (0) to green (4), and **Apply to requirements** turns your levels into requirement statuses ([how the score is calculated](#how-the-score-is-calculated)).
- **Clocks** set by the Rules, each with the rule that sets it:
  - breaches: the detailed report to the Board within **72 hours** of becoming aware (rule 7(2)(b)), with the immediate intimation, the notice to each affected Data Principal and the CERT-In 6-hour report alongside
  - grievances: the response period you publish, which may not exceed **90 days** (rule 14(3))
  - inactivity erasure for large platforms: **three years** from the last contact, with 48 hours' notice first (rule 8)
  - Significant Data Fiduciary: the DPIA and the data audit every **12 months** (rule 13(1))
  - appeals to TDSAT: **60 days** from an order of the Board (s.29)
  - rights requests: an internal 30-day target you can change, as the Act sets no period

  Each row shows the time left, *overdue*, *met* or *late*.
- **Penalty exposure** lists the seven items of the Schedule, and the requirements carry their item as an attribute, so you can filter and chart exposure.
- Breaches, grievances and audit findings raise an entry in the **action plan** in one click. Every register supports add, edit, delete, search, CSV import and export, and a PDF report.

### DPDPA template library

The **<img src="docs/icons/package.svg" width="16" height="16" alt=""> DPDPA template library** is a documentation toolkit for a DPDPA programme. It has **109 templates**, all ready to download, and together they map to all 72 requirements. You find it in the DPDPA Tools tab and in the [Template library](#template-library) under *Data Protection & Privacy*.

| Tier | Documents | Templates | Examples |
|---|---|---|---|
| **1** | Policies | 9 | Digital Personal Data Protection Policy, Notice and Consent Policy, Children's Data Policy, Grievance Redressal Policy |
| **2** | Standards, Methodologies & Statements | 15 | Privacy Notice (rule 3), Rule 6 Safeguards Standard, Data Principal Breach Notice (rule 7(1)), Inactivity Erasure Notice (rule 8(2)) |
| **3** | Procedures & Plans | 25 | Personal Data Breach Response Plan, Grievance Handling Procedure, Age Assurance and Verifiable Consent Procedure, Inactivity Erasure Procedure |
| **4** | Records, Registers, Notices & Forms | 60 | Personal Data Inventory, 72-Hour Detailed Report to the Board, Data Processing Agreement, Data Protection Impact Assessment |

The 12 categories run from **Governance and accountability** to **The Board, appeals and Consent Managers**, plus **Programme and assessment**. That category holds pre-filled workbooks:

- the **gap assessment workbook** of all 72 requirements on the 0–4 scale, with guidance and expected evidence
- the **applicability and maturity workbook**
- an indicative **map to the GDPR, UAE PDPL and ISO/IEC 27001:2022**
- a **penalty exposure assessment** against the Schedule
- a **commencement and Rules watch tracker**
- a **GDPR-to-DPDPA delta checklist** for organisations that already comply with the GDPR

Every template carries a **template ID** (such as `DPDPA-BRE-004`), its type and tier, and the **sections and rules** it supports (search `R.7` to find the breach templates). Replace the `[placeholders]` with your organisation's details, and have notices and contracts reviewed by Indian legal counsel before use.

The full catalogue is in **[docs/dpdpa-template-library.md](docs/dpdpa-template-library.md)**.

---

## Reports and exports

The **<img src="docs/icons/files.svg" width="16" height="16" alt=""> Reports & tools** sub-tab offers:

| Report | Contents | Formats |
|---|---|---|
| <img src="docs/icons/trending-up.svg" width="16" height="16" alt=""> Executive summary | One-page overview: score, status mix, families, priorities, compliance categories and top gaps | PDF |
| <img src="docs/icons/clipboard-list.svg" width="16" height="16" alt=""> Statement of Applicability | Applicability and justification with implementation status for every control | PDF · Excel · CSV |
| <img src="docs/icons/library.svg" width="16" height="16" alt=""> Complete control report | Every control with all its fields: requirement, guidance, evidence, notes and action items | PDF · Excel · CSV |
| <img src="docs/icons/target.svg" width="16" height="16" alt=""> Gap & remediation report | Applicable controls not yet fully implemented, ordered by priority (P1 Critical first) | PDF · Excel · CSV |
| <img src="docs/icons/triangle-alert.svg" width="16" height="16" alt=""> Risk register | Risks with scores, treatment, owners and linked controls (every framework with a Risks tab) | PDF · CSV |
| <img src="docs/icons/briefcase-business.svg" width="16" height="16" alt=""> Tool reports | Each register, questionnaire and workbench, from the framework's own Tools tab | PDF · CSV · Excel (SoA and applicability workbenches) |

**PDF** opens a print-ready page with the same SVG icons as the portal; use *Save as PDF* in the print dialog. On a phone, the page switches to a single column you can read on screen, with tables that scroll sideways. **Excel** reports are styled and include a summary sheet. In My assessment mode, all reports come from your own data.

![Animated walkthrough: the Reports & tools tab and the print-ready executive summary](docs/animations/reports.webp)

---

## Backup and restore of your assessment

- **<img src="docs/icons/save.svg" width="16" height="16" alt=""> Backup:** downloads your assessment for the current framework as `.json`. The file includes control statuses, SoA decisions, notes, evidence, action items, risks, score history and the data of every tool in the framework's Tools tab.
- **<img src="docs/icons/folder-open.svg" width="16" height="16" alt=""> Restore:** loads a backup file. It replaces the assessment currently in your browser.
- **↺ Reset:** clears your local assessment for that framework.
- **V1.0 compatible:** UAE IA backups use the same format as the original UAE IAR dashboard, so backups move freely between the two.

> Your assessment lives only in your browser. If you clear site data, or use a different browser or device, it will not be there. **Download a backup regularly.**

---

## Coming-soon frameworks

All 12 frameworks in the library are live today, so none currently shows as coming soon. When a new framework is added to the library before its content is ready, it gets an animated *Coming soon* page with a short description and a **Soon** badge in the library. It switches to **Live** once its content is published.

---

## Accessibility, mobile and responsive design

The whole portal adapts to smaller screens, including the landing page, dashboards, explorer, tools and reports. It is checked page by page with the [axe-core](https://github.com/dequelabs/axe-core) accessibility engine against WCAG 2.2 A and AA. The check covers 15 page types, from the landing page to a print-ready report, in night and day mode, at desktop and phone width, in both the Live portal and My assessment, and the pages checked report no issues.

**Keyboard and screen readers**

- Every filter in the controls explorer and the search box has a label that screen readers announce, such as *Filter by status*.
- The framework strip is a labelled navigation that announces the current framework, and the section sub-tabs (Dashboard, Controls, Tools…) say which one is selected.
- Headings follow in order on every page, so you can move through a page by its headings.
- Keyboard focus is always visible: every button, link, search box and filter shows a 2 px ring in the spot colour of the current mode.
- Scrollable areas, such as the controls, risk, register, SoA and transition tables and the dashboard lists, can be reached and scrolled with the keyboard, and screen readers announce each one by name.
- Every dropdown has a spoken name, including the register and risk filters and the dropdowns on each SoA row (for example *Maturity: A.5.1*). Action columns have a hidden *Actions* header.
- Messages, such as *Saved locally*, are announced by screen readers as they appear.

**Reading and contrast**

- Text meets the WCAG AA contrast ratio of 4.5 : 1, including the priority chips (P1–P4), the counts in the scope switch and the status and risk-level pills in the print-ready reports.
- A tool's header keeps its title and description at full width; the requirement references it covers wrap on a line of their own underneath.
- No text is smaller than 12 px, and links inside text are underlined, not only coloured.
- Icons are SVG drawings from the open-source [Lucide](https://lucide.dev/) set, used throughout the portal, the framework tools and the print-ready reports. They look the same on every device and take the colour of the text around them, instead of emoji, which each operating system draws differently.
- Larger icons, on framework cards, the framework header, tool and report cards and the *Why OCH* section, sit in a glassy 3D tile tinted with the framework's colour. The tile lifts and tilts slightly when you hover over its card or move to it with the keyboard.
- Screen readers skip the icons, since the label next to each icon already says what it is. Buttons that show only an icon, such as *Close* or *Delete*, have a spoken name.
- Dropdown lists show words only, without emoji. Flags, such as those for the UAE and the EU, are custom SVG drawings on the same grid as the icons, so they also look the same everywhere.

**Phones and touch screens**

- No page scrolls sideways on a phone. Filters fit the screen, and wide tables scroll inside their own box.
- On touch screens, everything you tap is at least 44 px tall: the framework chips, section tabs, mode switch, scope and filter chips, buttons, the template tree, search boxes, dropdowns and fields, breadcrumbs and footer links. The library on/off switches and the control IDs that link to a control keep their compact look, with a larger tap area around them. Checkboxes and radio buttons are 24 px.
- Search boxes, dropdowns and fields use 16 px text on phones and touch screens, so the page does not zoom in when you tap one.
- On a phone, the framework header is compact, so the sub-tabs appear on the first screen, even in My assessment: the breadcrumbs fit on one line, the icon sits beside the title, the mode switch shares a row with the live-updates dot, and Backup, Restore and Reset sit side by side. Control group titles use the full width of the screen, and the controls toolbar sets its fields two to a row.
- On a phone, the section sub-tabs (Dashboard, Controls, Tools…) scroll sideways to the one you are on, so it is always in view.
- On phones and short landscape screens, the header slides away while you scroll down and comes back as soon as you scroll up, so it does not take up the screen while you read. It stays in place while the menu is open.
- On a phone, messages appear just below the header, so they never cover the section tabs or block a tap. While a dialog is open, they appear at the bottom of the screen instead, so they never cover the dialog's title or first field.
- On narrow phones, the hub name in the header never runs under the sun/moon and menu buttons.
- The print-ready reports fit a phone screen: one column, two summary tiles a row, and each table scrolls sideways inside its own box. On touch screens no report text is smaller than 12 px; the printed page keeps its compact layout.
- Each header link marks the page you are on for screen readers, and the phone menu button says whether the menu is open.
- The framework strip fades at its edges while more frameworks are off-screen. On a desktop, arrow buttons at each end scroll it; on a touch screen, swipe it. On a phone, the framework you are on lines up at the start of the strip, so no chip is cut in half.
- Animations respect your device's *reduce motion* setting: the hero emblem, the icon tiles and the paper background then stay still, and the mode switch changes colours without the circular reveal.
- Text, links and status pills keep a contrast of at least 4.5:1 in both night and day mode, checked with axe-core on every main page.
- The mode switch is a labelled button ("Switch to day mode" or "Switch to night mode") that works with the keyboard.
- The hero emblem is decorative, so screen readers skip it; the page heading already names the hub.

---

## Privacy and security

- **My assessment never leaves your browser.** There is no account to create, and nothing you enter is uploaded. Reports built from your data are generated in your browser.
- **Published notes stay private by default.** Entity and auditor notes, evidence links, owners and tool records in the published data are not shown publicly unless the portal chooses to publish them.
- **Imported pages are sandboxed.** The original V1.0 page runs in a sandbox with a strict Content-Security-Policy. It cannot read the portal's cookies or call its API, and only trusted script hosts are allowed.
- **Your framework selection is local too.** Frameworks you switch off in the library are remembered in your browser only.
- **No third-party tracking scripts.**

---

## How the score is calculated

```
Compliance score = (fully implemented + ½ × partially implemented) ÷ (all controls − not applicable)
```

- **Implementation rate** uses the same formula on applicable controls.
- **Fully implemented %** counts only fully implemented controls.
- **Documentation coverage** is the share of controls with evidence or notes recorded.
- **Gap assessment readiness** scores Yes = 1, Partially = ½, No = 0, and leaves out N/A. The PCI DSS readiness checklist scores Compliant = 1, In progress = ½ and Not started = 0.
- **The DPDPA gap and maturity assessment** scores its 0–4 levels as 4 = 1, 3 = ¾, 2 = ½, 1 = ¼ and 0 = 0, and also leaves out N/A. *Apply to requirements* sets levels 3 and 4 to fully implemented, 1 and 2 to partially implemented, and 0 to not implemented.
- A readiness score shows **–** until at least one answer that counts has been given, so a section answered only with N/A is not shown as 0%.

## Status values

| Status | Meaning |
|---|---|
| <img src="docs/icons/status-implemented.svg" width="16" height="16" alt=""> Fully implemented | Control is in place and operating |
| <img src="docs/icons/status-partial.svg" width="16" height="16" alt=""> Partially implemented | Some elements are in place |
| <img src="docs/icons/status-planned.svg" width="16" height="16" alt=""> Planned | Scheduled on the roadmap |
| <img src="docs/icons/status-not-implemented.svg" width="16" height="16" alt=""> Not implemented | Gap: nothing in place |
| <img src="docs/icons/status-not-applicable.svg" width="16" height="16" alt=""> Not applicable | Excluded (with SoA justification) |
| <img src="docs/icons/status-not-assessed.svg" width="16" height="16" alt=""> Not assessed | Not reviewed yet |

Imports and restores also recognise common synonyms (*Yes / Partial / No / N/A / Compliant / In progress…*).

---

## Credits, data sources and licences

- **UAE IA control library:** UAE Information Assurance Regulation V1.1, from the original *Open Compliance Hub, UAE IAR Dashboard* (V1.0) by Sajin Shivdas. The UAE IA template library is original; its templates quote the control statements, implementation guidance and evidence items of that control library.
- **ISO/IEC 27001:2022 dataset:** control titles, paraphrased descriptions, ISO/IEC 27002:2022 attributes. Clause and control descriptions are based on the MIT-licensed [MCP-Server-for-ISO27001](https://github.com/sushegaad/MCP-Server-for-ISO27001) by Hemant Naik.
- **PCI DSS v4.0.1 requirements:** requirement numbering and statements from the BSD-3-Clause [ComplianceAsCode](https://github.com/ComplianceAsCode/content) control file. The readiness checklist, SAQ wizard, tool text and the PCI DSS template library are original; the templates quote only the short requirement statements of that control file. The official standard and SAQs can be downloaded free from the [PCI Security Standards Council](https://www.pcisecuritystandards.org/document_library/); this portal is not affiliated with PCI SSC.
- **ISO 9001:2015 requirements:** the requirement descriptions, guidance, gap questions, QMS Tools and the ISO 9001 template library are original paraphrases written for self-assessment, with no text from the standard. 
- **ISO/IEC 42001:2023 requirements and controls:** the descriptions, guidance, gap questions, AIMS Tools and the ISO 42001 template library are original paraphrases written for self-assessment, with no text from the standard. EU AI Act and NIST AI RMF links are indicative orientation aids. 
- **NIST CSF 2.0:** functions, categories, subcategories, implementation examples and the CSF 1.1 → 2.0 links come from NIST's official OSCAL catalog in [usnistgov/oscal-content](https://github.com/usnistgov/oscal-content). NIST CSF is a work of the US Government and is not subject to copyright in the United States; it is used here with attribution. The evidence lists, questions, attributes, ISO 27001 links, CSF Tools and the NIST CSF template library are original. This portal is not affiliated with or endorsed by NIST.
- **GDPR:** the text of Regulation (EU) 2016/679 is shown with attribution to the Official Journal of the European Union, which is the only authentic version; each requirement links to it on [EUR-Lex](https://eur-lex.europa.eu/eli/reg/2016/679/oj). EU legal texts may be reused under Commission Decision 2011/833/EU. The working copy of the text was taken from [gdpr-info.eu](https://gdpr-info.eu/). The summaries, points to check, guidance, questions, attributes, ISO links, GDPR Tools and the GDPR template library are original. This portal is not legal advice.
- **UAE PDPL:** the text of Federal Decree-Law No. 45 of 2021 is shown in the hub's own English working translation of the Arabic text published in the Official Gazette, which is the only authentic version; each requirement links to the law on the [UAE Legislation portal](https://uaelegislation.gov.ae/en/legislations/1972). The summaries, points to check, guidance, questions, attributes, GDPR and ISO links, UAE PDPL Tools and the UAE PDPL template library are original. This portal is not affiliated with the UAE Data Office and is not legal advice.
- **ADHICS V2:** the control demands of the Abu Dhabi Healthcare Information and Cyber Security Standard (DOH/SD/ICSO/ADHICS/V2/2024) are © Department of Health – Abu Dhabi and are quoted with attribution so they can be assessed; each control links to the [standard](https://www.doh.gov.ae/-/media/Feature/Resources/Standards/ADHICS-v2-standard.ashx). The control categories and the UAE IA mapping come from its appendices. The incident and breach clocks follow the [Implementation Guideline](https://www.doh.gov.ae/-/media/Feature/Resources/Guidelines/ADHICS-v2-implemetation-guideline.ashx), and the backup tracking follows DoH [Circular 191/2026](https://www.doh.gov.ae/-/media/FF8577BD1BFA4892AB35B6AAE235847C.ashx). See the [AAMEN programme](https://www.doh.gov.ae/en/programs-initiatives/Aamen) for all official documents. The guidance, questions, attributes, ISO and PDPL links, ADHICS Tools and the ADHICS template library are original. This portal is not affiliated with DoH.
- **SOC 2:** the criterion statements of the [2017 Trust Services Criteria (with Revised Points of Focus – 2022)](https://www.aicpa-cima.com/resources/download/2017-trust-services-criteria-with-revised-points-of-focus-2022) are © AICPA and are quoted with attribution so they can be assessed; points of focus are listed by title only. The criteria structure and point-of-focus titles were checked against the open data of [CISO Assistant](https://github.com/intuitem/ciso-assistant-community) and [OpenGRC](https://github.com/LeeMangold/OpenGRC). The system description tool follows the [2018 Description Criteria (DC 200)](https://www.aicpa-cima.com/resources/download/get-description-criteria-for-your-organizations-soc-2-r-report); see the [AICPA SOC 2 page](https://www.aicpa-cima.com/topic/audit-assurance/audit-and-assurance-greater-than-soc-2) and the [proposed 2027 criteria](https://www.aicpa-cima.com/resources/download/aicpa-exposure-drafts-proposed-2027-soc-2-trust-services-criteria-and-description-criteria). SOC 2® is a registered trademark of the AICPA. The guidance, questions, attributes, ISO, CSF and GDPR links, SOC 2 Tools and the SOC 2 template library are original. This portal is not affiliated with the AICPA.
- **HIPAA:** the regulation text is from [45 CFR Part 160](https://www.ecfr.gov/current/title-45/subtitle-A/subchapter-C/part-160) and [Part 164](https://www.ecfr.gov/current/title-45/subtitle-A/subchapter-C/part-164) on eCFR and from the [2026 Privacy Rule (91 FR 74848)](https://www.federalregister.gov/documents/2026/11/19/2026-23429/hipaa-privacy-rule-changes-to-support-coordinated-care-and-individual-engagement-and-reduce), US government works in the public domain. The rule-change tags follow the [Security Rule proposals (90 FR 898)](https://www.federalregister.gov/documents/2025/01/06/2024-30983/hipaa-security-rule-to-strengthen-the-cybersecurity-of-electronic-protected-health-information) and the [2024 reproductive health care rule](https://www.federalregister.gov/documents/2024/04/26/2024-08503/hipaa-privacy-rule-to-support-reproductive-health-care-privacy) as limited by *Purl v. HHS* (N.D. Tex. 2025); see also [NIST SP 800-66r2](https://csrc.nist.gov/pubs/sp/800/66/r2/final) and the [HHS HIPAA pages](https://www.hhs.gov/hipaa). The guidance, questions, attributes, ISO, CSF and GDPR links, HIPAA Tools and the HIPAA template library are original. This portal is not affiliated with HHS.
- **India DPDPA:** the text of the Digital Personal Data Protection Act, 2023 and the Digital Personal Data Protection Rules, 2025 is reproduced from the Gazette of India, which prevails, together with original commentary (Copyright Act, 1957, s.52(1)(q)); each requirement links to the official text on [legislative.gov.in](https://www.legislative.gov.in/acts/digital-personal-data-protection-act-2023) or [meity.gov.in](https://www.meity.gov.in/data-protection-framework). The summaries, points to check, guidance, questions, attributes, cross-framework links, DPDPA Tools and the DPDPA template library are original. This portal is not affiliated with the Government of India or the Data Protection Board of India and is not legal advice.
- **Charts:** [Chart.js](https://www.chartjs.org/) (MIT).
- **Icons:** [Lucide](https://lucide.dev/) (ISC). The flag icons are original drawings.
**ISO copyright:** ISO/IEC 27001, ISO/IEC 27002, ISO 9001 and ISO/IEC 42001 are copyrighted by ISO and IEC. This portal contains only control identifiers, titles and paraphrased descriptions, never the normative text of the standards. Buy the official standards from [iso.org](https://www.iso.org/standard/27001) or your national standards body.

---

## Licence

This project is released under the [MIT License](LICENSE) © 2026 Sajin Shivdas. The same licence covers every template in the Template library.

Third-party content keeps its own licence: Chart.js is MIT-licensed; reused ISO 27001 descriptions (MCP-Server-for-ISO27001, MIT) and PCI DSS requirement statements (ComplianceAsCode, BSD-3-Clause) keep their notices, which the portal serves as *third-party notices* next to the templates. ISO/IEC standards themselves remain the copyright of ISO and IEC.

---

## Disclaimer

Open Compliance Hub is a self-assessment and tracking aid. It does not give legal advice and it is not a certification. Always check requirements against the official text of each regulation or standard and with your auditors or regulator.

---

<div align="center">

**Open Compliance Hub** · Open-Source Compliance Toolkit

Made by [Sajin Shivdas](https://sajinshivdas.com/)

</div>
