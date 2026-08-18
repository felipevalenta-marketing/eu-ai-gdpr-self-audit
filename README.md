# GDPR Self-Audit - Company Intelligence Agent

## Overview
This repository contains Felipe Valencia's first-pass GDPR self-audit of Project 3. The audited system is an Autonomous Company Research and Executive Report Generation Agent / Company Intelligence Agent. The assessment distinguishes the educational prototype from any future production deployment.

## System in Brief
The system accepts company-research requests, resolves a target company, retrieves evidence from SEC filings and other external sources, and uses chunking, embeddings, and vector storage to assemble research output for human review. It is primarily company-focused, but incidental personal data can enter through free-text requests, public filings, news, search results, and derived representations.

## Bottom-Line Recommendation
**PROCEED WITH CONDITIONS**

Controlled development may continue, but production processing of real personal data should wait until the identified governance, retention, rights, and vendor-transfer conditions are addressed.

## Key GDPR Findings
- Incidental personal-data processing is possible through unstructured external content.
- Article 9 data is not intentionally required, though incidental exposure is possible.
- Article 22-style person-level automated decision-making is not evidenced.
- A legitimate-interests route may be plausible for some future processing, but formal validation is still needed.
- DPIA is likely required or strongly advisable before production.
- Vendor roles, transfer arrangements, and retention periods remain unresolved from the repository evidence.
- Data-subject access, rectification, restriction, and especially erasure are not fully supported end to end.
- Embeddings and vector storage can preserve personal-data-bearing material in derived form.

## Law Stacking
The prior AI Act assessment classified the current intended use as **Minimal Risk**. No current ePrivacy trigger or material Data Act trigger was evidenced. Those findings do not remove GDPR obligations.

## Priority Actions
1. Finalize legal basis, controller/processor allocation, and vendor/transfer evidence.
2. Complete a pre-production DPIA and implement minimisation controls.
3. Implement retention and rights workflows across source data, chunks, embeddings, caches, and outputs.

## Accountability Result
**PARTIALLY**

The audit shows meaningful educational accountability evidence, but not enough operational proof for unrestricted production compliance.

## Privacy by Design Result
**0 PASS / 6 FAIL / 0 UNKNOWN**

This reflects the current prototype's lack of production-grade privacy controls. It does not mean the project is prohibited; it means the current design is not yet ready for live personal-data processing without remediation.

## File Map
- [01_data_processing_brief.md](01_data_processing_brief.md) - factual overview of inputs, sources, processing, outputs, and unknowns.
- [02_personal_data_inventory.md](02_personal_data_inventory.md) - inventory of company data, personal data, and potential personal data.
- [03_role_map.md](03_role_map.md) - controller/processor and vendor role analysis with DPA and transfer gaps.
- [04_lawful_basis_assessment.md](04_lawful_basis_assessment.md) - purpose-by-purpose Article 6 analysis and LIA framing.
- [05_risk_and_rights_analysis.md](05_risk_and_rights_analysis.md) - Article 9, Article 22, DPIA screening, and rights friction.
- [06_law_stacking_check.md](06_law_stacking_check.md) - AI Act, ePrivacy, and Data Act cross-check.
- [07_client_compliance_memo.md](07_client_compliance_memo.md) - client-facing recommendation memo and priority actions.
- [08_accountability_test.md](08_accountability_test.md) - accountability register and regulator-facing gap analysis.
- [09_data_protection_by_design_checklist.md](09_data_protection_by_design_checklist.md) - privacy-by-design checklist, target state, and remediation priorities.

## Methodology and Evidence Limits
Conclusions are based on Project 3 repository evidence and the self-audit work in this lab. Unknown facts remain unknown or TBD. The audit documents created here do not prove that controls existed in the original implementation. No unsupported production contracts, transfer mechanisms, or policies were assumed.

## Disclaimer
This repository is an educational first-pass compliance assessment and is not legal advice, a DPIA, a conformity assessment, or certification.
