# Third-Party Risk Assessment – Smile Identity Inc. (Smile ID)

**KalahariPay Financial Technologies (Pty) Ltd**

## 1. Document Control

| Attribute | Details |
|---|---|
| Document ID | KP-TPRM-001 |
| Title | Tier-1 Vendor Risk Assessment – Smile Identity Inc. |
| Version | 1.0 |
| Classification | Internal – Restricted |
| Assessment Owner | CISO / Head of GRC |
| Business Owner | Head of Product (KYC) |
| Assessment Date | 2026-12-01 |
| Next Review | 2027-12-01 (annual) or on material change |
| Linked Items | RSK-03; GAP-02 (GV.SC-06); POAM-04; KP-POL-001 §5.8; KP-IRP-001 |

> **Evidence note:** vendor-reported control information below must be validated against actual artefacts (SOC 2 report, ISO certificate, pen-test summary) during due diligence. Items marked "To verify" were not yet evidenced.

## 2. Vendor Overview

| Attribute | Details |
|---|---|
| Vendor | Smile Identity Inc. |
| Service | Biometric identity verification (selfie/liveness, ID document verification) via API for KYC onboarding |
| Integration | API calls from KalahariPay onboarding services; results stored in `kp-kyc-kyb-s3-prod` |
| Data processed | Facial biometrics, government ID images, names, ID numbers, dates of birth (special/sensitive personal data) |
| Data subjects | Retail wallet users and merchants' beneficial owners (Botswana, South Africa, other SADC markets) |
| Onboarding history | Onboarded rapidly at launch without questionnaire or DPA (Finding 2) |
| Cross-border | Data processed outside Botswana/South Africa; transfer basis requires documentation |

## 3. Executive Risk Summary

**Recommendation: CONDITIONAL APPROVAL.**

Smile ID is business-critical to KYC onboarding and processes high-sensitivity biometric data. The service shows an adequate baseline of security attestations, but KalahariPay lacks a signed DPA and the vendor's breach-notification commitment does not meet KalahariPay's regulatory timelines (BoB ≤ 24 h; Botswana DPA and POPIA ≤ 72 h). Inherent risk is **High**; with the three mandatory conditions in Section 7 met, residual risk is expected to be **Medium** (aligned with RSK-03 residual 6). Continued use is permitted only while conditions are tracked under POAM-04 with a 90-day maximum exception (KP-POL-001 §7).

## 4. Vendor Inherent Risk Tiering

| Criterion | Assessment | Score (1–5) |
|---|---|---|
| Data sensitivity | Biometrics and government ID (special personal information) | 5 |
| Data volume | Hundreds of thousands of records | 4 |
| Business criticality | KYC is mandatory for onboarding; no hot-standby alternative | 4 |
| System access | API only; no direct access to KalahariPay infrastructure | 2 |
| Regulatory exposure | Botswana DPA, POPIA, FIA AML/CFT, BoB | 5 |
| Substitutability | Moderate; migration requires re-integration | 3 |
| **Overall inherent tier** | **Tier 1 – Critical (High inherent risk)** | **23 / 30** |

Tier definitions: Tier 1 (≥ 20) annual full assessment and continuous monitoring; Tier 2 (12–19) annual questionnaire; Tier 3 (< 12) onboarding review.

## 5. Control Evaluation

| # | Control Domain | Requirement | Vendor Evidence / Finding | Result | Linked Reference |
|---|---|---|---|---|---|
| 1 | Independent assurance | Current SOC 2 Type II | SOC 2 Type II reported; report to be obtained and bridge letter reviewed | Pass – to verify | A.5.22; GV.SC-07 |
| 2 | Security management | ISO/IEC 27001:2022 certification | Certification claimed; certificate scope and validity to be verified | Pass – to verify | A.5.19 |
| 3 | Encryption | TLS 1.2+ in transit; AES-256 at rest; key management | Stated as met | Pass | PR.DS-01/02; A.8.24 |
| 4 | Identity and access | MFA, RBAC, least privilege, access logging for vendor staff | Stated as met; API key rotation for KalahariPay tenant to be enforced | Pass – with observation | PR.AA-01; A.5.15 |
| 5 | Penetration testing | Annual independent pen test with remediation of Critical/High | Annual test stated; executive summary to be obtained | Pass – to verify | ID.RA-01; A.8.8 |
| 6 | Breach notification SLA | Notice to KalahariPay ≤ 24 hours of discovery | Vendor standard terms offer 72 hours | **Exception** (does not meet BoB ≤ 24 h) | RS.CO-02; KP-IRP-001 §7 |
| 7 | Data Processing Agreement | Signed DPA with purpose limitation, sub-processors, cross-border terms, deletion on termination, audit rights | None executed | **Exception** (GAP-02) | A.5.20; GV.SC-05 |
| 8 | Data retention and deletion | Vendor deletes biometric/ID data after verification per agreed schedule | Retention period undocumented | Open – to resolve in DPA | PR.DS-11; POPIA s.14 |
| 9 | Sub-processors | Disclosed list and change notification | Not yet provided | Open | A.5.21 |

## 6. Complementary User Entity Controls (CUEC) Gap Check

CUECs are controls the vendor's SOC 2 report expects KalahariPay to operate.

| CUEC | Expected KalahariPay Control | KalahariPay Status | Gap | Action |
|---|---|---|---|---|
| CUEC-01 | Protect API credentials and rotate regularly; restrict by environment and IP | Keys held in application config; rotation not enforced | **Gap** | Store in AWS Secrets Manager; rotate every 90 days; allow-list egress (POAM-04) |
| CUEC-02 | Restrict access to KYC results and ensure only authorised users view verification data | Developers hold standing broad AWS access (GAP-01) | **Gap** | Close via POAM-01 and POAM-02 |
| CUEC-03 | Monitor API use and promptly report suspected compromise or anomalies to vendor | Basic Datadog metrics; no vendor-escalation procedure | **Partial** | Add detections and include vendor contact in KP-IRP-001 playbook |

## 7. Mandatory Conditions for Approval

| # | Condition | Owner | Due | POA&M |
|---|---|---|---|---|
| C1 | Execute a DPA meeting Botswana DPA and POPIA requirements (purpose limitation, sub-processor disclosure, cross-border transfer basis, retention and deletion, audit rights) | Legal / DPO | 2027-01-15 | POAM-04 |
| C2 | Contractually secure breach notification to KalahariPay within 24 hours (or document compensating process); validate SOC 2 Type II, ISO 27001 and pen-test evidence | CISO / Legal | 2027-01-15 | POAM-04 |
| C3 | Close CUEC-01 to CUEC-03 gaps: secret rotation, access restriction to KYC data, vendor-incident monitoring and escalation | VP Engineering | 2027-02-28 | POAM-01, POAM-02, POAM-04 |

Failure to meet a condition by its due date requires escalation to the Audit & Risk Committee and may result in suspension of the integration or approval of a time-limited exception.

## 8. Risk Linkage

| Item | Reference |
|---|---|
| Risk | RSK-03 (inherent 16 High; residual 6 Medium) |
| Gap | GAP-02 (GV.SC-06) |
| POA&M | POAM-04 |
| Related | RSK-02, RSK-05 (KYC data stores), KP-IRP-001 |

## 9. Sign-Off

| Role | Name | Decision | Signature / Date |
|---|---|---|---|
| CISO / Head of GRC | | Conditional Approval | |
| Data Protection Officer | | Conditional Approval | |
| General Counsel | | Conditional Approval | |
| Head of Product (Business Owner) | | Acknowledged | |
| VP Engineering | | Acknowledged | |
