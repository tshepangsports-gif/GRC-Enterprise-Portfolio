# NIST CSF 2.0 Gap Analysis and Plan of Action & Milestones (POA&M)

**KalahariPay Financial Technologies (Pty) Ltd**

## 1. Document Control

| Attribute | Details |
|---|---|
| Document ID | KP-AUD-001 |
| Title | NIST CSF 2.0 Gap Analysis and POA&M |
| Version | 1.0 |
| Classification | Internal – Restricted |
| Owner | CISO / Head of GRC |
| Approver | Board Audit & Risk Committee |
| Effective Date | 2026-12-01 |
| Review Cycle | Monthly POA&M status; quarterly maturity reassessment |
| Related Documents | KP-POL-001, KP-IRP-001, KP-RSK-001, KP-TPRM-001 |

## 2. Executive Summary

KalahariPay's current NIST CSF 2.0 maturity is **2.1 / 4.0** (between Tier 2 "Risk Informed" and Tier 3 "Repeatable"). The target is **3.2 / 4.0** (Tier 3 "Repeatable") within 12 months, supporting ISO/IEC 27001:2022 certification and Tier-1 bank partnerships. Four priority gaps (GAP-01 to GAP-04) derive from the built-in audit findings and map to the Critical and High risks in KP-RSK-001. Six POA&M items (POAM-01 to POAM-06) close the gaps.

## 3. Maturity Scale (NIST Implementation Tiers, scored 0–4)

| Score | Tier | Description |
|---|---|---|
| 0 | Not Implemented | No process or control |
| 1 | Tier 1 – Partial | Ad hoc, reactive; limited awareness of cyber risk |
| 2 | Tier 2 – Risk Informed | Practices approved by management but not organisation-wide policy |
| 3 | Tier 3 – Repeatable | Formal policy; consistent, regularly updated practices |
| 4 | Tier 4 – Adaptive | Continuous improvement using lessons learned and threat intelligence |

### 3.1 Current vs Target Maturity by CSF Function

| CSF 2.0 Function | Current | Target | Delta | Key Gap / Baseline |
|---|---|---|---|---|
| GOVERN (GV) | 2.0 | 3.4 | +1.4 | GAP-02 (GV.SC-06) |
| IDENTIFY (ID) | 2.4 | 3.2 | +0.8 | BASE-01 |
| PROTECT (PR) | 2.0 | 3.3 | +1.3 | GAP-01 (PR.AA-05), GAP-03 (PR.DS-11), BASE-02 |
| DETECT (DE) | 2.4 | 3.1 | +0.7 | BASE-03 |
| RESPOND (RS) | 1.6 | 3.2 | +1.6 | GAP-04 (RS.CO-02) |
| RECOVER (RC) | 2.2 | 3.0 | +0.8 | BASE-04 |
| **Overall (mean)** | **2.1** | **3.2** | **+1.1** | |

## 4. Gap Analysis

Priority: P1 = Critical/High, P2 = Medium, — = compliant.

| ID | CSF 2.0 Subcategory | ISO 27001:2022 Annex A | Condition / Finding | Status | Priority | Linked Risk | POA&M |
|---|---|---|---|---|---|---|---|
| GAP-01 | PR.AA-05 – Access permissions follow least privilege and separation of duties | A.5.15, A.5.18, A.8.2 | Developers hold standing AWS PowerUserAccess in staging and production | **Non-compliant** | P1 | RSK-01 | POAM-01 |
| GAP-02 | GV.SC-06 – Due diligence is performed before entering supplier relationships | A.5.19, A.5.20, A.5.21, A.5.22 | Smile ID and Zendesk onboarded with no security questionnaire or signed DPA | **Non-compliant** | P1 | RSK-03, RSK-10 | POAM-04 |
| GAP-03 | PR.DS-11 – Backups/data lifecycle; data minimisation and retention | A.5.33, A.8.10, A.5.34 | No S3 lifecycle deletion for KYC records; bucket misconfiguration risk | **Non-compliant** | P1 | RSK-02, RSK-05 | POAM-02 |
| GAP-04 | RS.CO-02 – Internal and external stakeholders are notified of incidents | A.5.24, A.5.26, A.5.5 | No unified IRP with regulatory notification workflow (KP-IRP-001 drafted) | **Non-compliant** | P1 | RSK-06 | POAM-03 |
| BASE-01 | ID.AM-01/02 – Asset inventory | A.5.9 | Inventory exists for crown jewels; incomplete for SaaS and shadow IT | Partially compliant | P2 | RSK-12 | Tracked in BAU |
| BASE-02 | PR.DS-01/02 – Data-at-rest and in-transit protection | A.8.24 | TLS and KMS/HSM encryption in place; key-rotation evidence incomplete | Largely compliant | — | RSK-11 | Monitor |
| BASE-03 | DE.CM-01 – Networks and systems are monitored | A.8.15, A.8.16 | Datadog centralised logging; PAN in logs and limited detection use cases | Partially compliant (Medium) | P2 | RSK-11 | POAM-06 |
| BASE-04 | RC.RP-01 – Recovery plan executed | A.5.29, A.5.30, A.8.13 | DR region and backups exist; failover untested; ransomware-immutable backups pending | Partially compliant (Medium) | P2 | RSK-08, RSK-09 | Tracked in BAU |
| BASE-05 | PR.PS-06 – Secure software development practices | A.8.25, A.8.28 | Code review and scanning in place; not enforced uniformly; API authorisation testing weak | Partially compliant (Medium) | P2 | RSK-04, RSK-07 | POAM-05, POAM-06 |

## 5. Plan of Action and Milestones (POA&M)

| POA&M ID | Action | Linked Risk | Linked Gap | Owner | Milestones | Verification Criteria | Target Date | Status |
|---|---|---|---|---|---|---|---|---|
| POAM-01 | Replace standing AWS PowerUserAccess with JIT privileged access (IAM Identity Center permission sets, approval workflow, time-bound sessions) | RSK-01 | GAP-01 | VP Engineering | M1: inventory privileged roles (2026-12-15); M2: JIT pilot on staging (2027-01-15); M3: production cutover and removal of standing access (2027-02-15); M4: first quarterly access review (2027-02-28) | IAM Access Analyzer/CloudTrail show zero standing PowerUser assignments; JIT requests logged and approved; access review signed | 2027-02-28 | Open |
| POAM-02 | Secure and govern KYC vault: Block Public Access, least-privilege policy, KMS, Macie; define retention schedule and implement S3 lifecycle expiry; purge legacy data | RSK-02, RSK-05 | GAP-03 | VP Engineering (technical); DPO (retention) | M1: bucket configuration audit and fix (2026-12-20); M2: retention schedule approved by Legal/DPO (2027-01-10); M3: lifecycle rules live (2027-01-20); M4: backlog purge with certificate (2027-02-28) | AWS Config rules compliant; Macie reports no public exposure; lifecycle rule evidence; deletion log reconciled by DPO | 2027-02-28 | Open |
| POAM-03 | Approve and operationalise KP-IRP-001: CSIRT appointed, templates, BoB/DPA/POPIA notification workflow, tabletop exercise | RSK-06 | GAP-04 | CISO / Head of GRC | M1: IRP approved by Board committee (2026-12-15); M2: CSIRT training (2026-12-31); M3: tabletop with simulated 24 h BoB notice (2027-01-31) | Signed IRP; exercise report shows notification drafted within 24 h; action items tracked | 2027-01-31 | In progress (draft complete) |
| POAM-04 | Complete TPRM for Smile ID (KP-TPRM-001) and Zendesk; sign DPAs with 24 h breach notice and sub-processor terms; extend to Snowflake | RSK-03, RSK-10 | GAP-02 | CISO / Legal (DPO) | M1: Smile ID conditional approval (2026-12-15); M2: Smile ID DPA signed (2027-01-15); M3: Zendesk assessment and DPA (2027-02-15); M4: Snowflake assessment (2027-03-31) | Executed DPAs on file; completed questionnaires and evidence; vendor register updated | 2027-03-31 | In progress |
| POAM-05 | Harden CI/CD: OIDC short-lived roles, branch protection, pinned Actions, signed artifacts, scanning gates, Terraform approval | RSK-04 | BASE-05 | VP Engineering | M1: remove static AWS keys (2027-01-31); M2: branch protection and required reviews (2027-02-15); M3: SAST/SCA/secret scanning gates enforced (2027-03-31) | GitHub audit export; no long-lived keys; pipeline policy tests pass | 2027-03-31 | Open |
| POAM-06 | Remediate Wallet API BOLA and PAN-in-logs: authorisation enforcement and tests, log masking, Datadog purge, retest | RSK-07, RSK-11 | BASE-03, BASE-05 | VP Engineering / CISO | M1: hotfix BOLA (2026-12-31); M2: log masking and index purge (2027-01-15); M3: independent pen-test retest (2027-01-31) | Pen-test retest closes finding; Datadog sensitive-data scanner shows zero PAN matches for 30 days | 2027-01-31 | Open |

## 6. Traceability Matrix

| Risk | Gap | POA&M |
|---|---|---|
| RSK-01 | GAP-01 | POAM-01 |
| RSK-02, RSK-05 | GAP-03 | POAM-02 |
| RSK-06 | GAP-04 | POAM-03 |
| RSK-03, RSK-10 | GAP-02 | POAM-04 |
| RSK-04 | BASE-05 | POAM-05 |
| RSK-07, RSK-11 | BASE-03, BASE-05 | POAM-06 |
| RSK-08, RSK-09 | BASE-04 | BAU |
| RSK-12 | BASE-01 | BAU |

## 7. Roadmap to Target Maturity (3.2 / 4.0)

| Quarter | Focus | Expected Overall Maturity |
|---|---|---|
| Q4 2026 | IRP approval, KYC bucket fixes, privileged role inventory | 2.1 → 2.4 |
| Q1 2027 | JIT access, DPAs, retention, API and logging fixes, CI/CD hardening | 2.4 → 2.8 |
| Q2–Q4 2027 | DR testing, continuous monitoring, ISO 27001 audit readiness | 2.8 → 3.2 |

## 8. Approval

| Role | Name | Signature / Date |
|---|---|---|
| CISO / Head of GRC | | |
| VP Engineering | | |
| Board Audit & Risk Committee Chair | | |
