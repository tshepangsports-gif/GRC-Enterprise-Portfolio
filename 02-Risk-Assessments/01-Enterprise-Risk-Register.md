# Enterprise Risk Register

**KalahariPay Financial Technologies (Pty) Ltd**

## 1. Document Control

| Attribute | Details |
|---|---|
| Document ID | KP-RSK-001 |
| Title | Enterprise Risk Register |
| Version | 1.0 |
| Classification | Internal – Restricted |
| Owner | CISO / Head of GRC |
| Approver | Board Audit & Risk Committee |
| Effective Date | 2026-12-01 |
| Review Cycle | Quarterly (Critical/High risks monthly) |
| Related Documents | KP-POL-001, KP-IRP-001, KP-AUD-001 (Gaps and POA&M), KP-TPRM-001 |

## 2. Methodology

Risks are assessed qualitatively: **Risk Score = Likelihood (1–5) × Impact (1–5)**. *Inherent* scores assume current controls (including identified weaknesses); *Residual* scores assume the Remediation Plan is complete and effective. Impact is assessed against the four crown-jewel assets, regulatory exposure (BoB, FIA, Botswana DPA, POPIA, PCI DSS) and customer-fund safety.

### 2.1 Likelihood Scale

| Score | Level | Description |
|---|---|---|
| 1 | Rare | Not expected within 3 years |
| 2 | Unlikely | Could occur within 1–3 years |
| 3 | Possible | Could occur within the next year |
| 4 | Likely | Expected within 6–12 months |
| 5 | Almost Certain | Occurring now or expected within 6 months |

### 2.2 Impact Scale

| Score | Level | Description |
|---|---|---|
| 1 | Negligible | No customer impact; < BWP 50k |
| 2 | Minor | Limited disruption; minor regulatory query |
| 3 | Moderate | Partial service impact; regulatory notice; limited data exposure |
| 4 | Major | Significant breach or outage; regulatory sanction; loss of partner confidence |
| 5 | Severe | Mass data compromise, ledger integrity loss, licence or PCI/bank-partnership jeopardy |

### 2.3 5×5 Scoring Matrix

| Likelihood ↓ / Impact → | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| **5** | 5 Low | 10 Med | 15 High | **20 Crit** | **25 Crit** |
| **4** | 4 Low | 8 Med | 12 High | 16 High | **20 Crit** |
| **3** | 3 Low | 6 Med | 9 Med | 12 High | 15 High |
| **2** | 2 Low | 4 Low | 6 Med | 8 Med | 10 Med |
| **1** | 1 Low | 2 Low | 3 Low | 4 Low | 5 Low |

### 2.4 Rating Bands and Treatment Expectations

| Rating | Score | Expectation |
|---|---|---|
| Critical | 20–25 | Immediate action; Board notification; treat within 90 days |
| High | 12–19 | Executive-owned plan; treat within 180 days |
| Medium | 6–11 | Management-owned; monitor quarterly |
| Low | 1–5 | Accept/monitor under BAU |

## 3. Enterprise Risk Register

Format: L × I = score. Dates are target completion dates for the remediation plan.

| Risk ID | Risk Title and Description | Asset | Inherent (L×I) | Rating | Treatment | Remediation Plan | Residual (L×I) | Residual Rating | Owner | Target Date | Links |
|---|---|---|---|---|---|---|---|---|---|---|---|
| RSK-01 | **Standing AWS PowerUserAccess.** Developers retain persistent PowerUserAccess in staging/prod; compromised credential or insider misuse gives broad access to CDE and data stores. | All (A01–A04) | 4×5 = **20** | Critical | Mitigate | Remove standing access; implement JIT privileged access via IAM Identity Center with approval, MFA and 4-hour sessions; quarterly access reviews; alert on privileged use. | 2×4 = **8** | Medium | VP Engineering | 2027-02-28 | GAP-01; POAM-01 |
| RSK-02 | **Misconfigured KYC S3 bucket.** `kp-kyc-kyb-s3-prod` permissions risk mass exfiltration of 400,000+ ID documents. | A03 | 4×5 = **20** | Critical | Mitigate | Enable account-level S3 Block Public Access; least-privilege bucket policy and VPC endpoint; KMS CMK; Macie scanning; access logging and anomaly alerts; Config rules. | 2×4 = **8** | Medium | VP Engineering / DPO | 2027-01-31 | GAP-03; POAM-02 |
| RSK-03 | **Unvetted SaaS vendors (Smile ID, Zendesk) without DPAs.** Personal and biometric data processed without due diligence or contractual safeguards. | A03 / PII | 4×4 = **16** | High | Mitigate | Complete TPRM assessments; execute DPAs with 24 h breach-notice and sub-processor terms; cross-border transfer basis; annual reassessment. | 2×3 = **6** | Medium | CISO / Legal (DPO) | 2027-02-28 | GAP-02; POAM-04; KP-TPRM-001 |
| RSK-04 | **CI/CD supply chain compromise.** Malicious code or stolen credentials in `github-terraform-prod` with administrative AWS roles. | A04 | 3×5 = **15** | High | Mitigate | OIDC short-lived roles with least privilege; branch protection and mandatory reviews; signed commits/artifacts; pinned GitHub Actions; SCA/SAST/secret scanning; Terraform plan approval gates. | 2×4 = **8** | Medium | VP Engineering | 2027-03-31 | POAM-05 |
| RSK-05 | **Indefinite KYC retention.** No lifecycle deletion in S3, breaching data minimisation under POPIA and Botswana DPA. | A03 | 5×4 = **20** | Critical | Mitigate | Define retention schedule (legal minimum, e.g. 5 years post-relationship per AML rules); S3 lifecycle expiry; purge/anonymise legacy backlog with Legal sign-off; DPO attestation. | 1×3 = **3** | Low | DPO | 2027-02-28 | GAP-03; POAM-02 |
| RSK-06 | **Missing IRP delays BoB 24-hour notice.** No unified plan for legal and regulatory notification. | All | 4×5 = **20** | Critical | Mitigate | Approve and publish KP-IRP-001; assign CSIRT; tabletop exercise including BoB 24 h notification; notification templates. | 2×3 = **6** | Medium | CISO / Head of GRC | 2027-01-31 | GAP-04; POAM-03; KP-IRP-001 |
| RSK-07 | **Wallet API BOLA flaw.** Broken object-level authorisation allows access to other users' wallets and data. | A02 / A01 | 3×5 = **15** | High | Mitigate | Enforce object-level authorisation in service layer; authorisation test suite; API gateway policy; targeted pen test and retest; abuse-rate detection. | 1×4 = **4** | Low | VP Engineering | 2027-01-31 | POAM-06 |
| RSK-08 | **Ransomware on `prod-ledger-rds`.** Encryption or tampering of ledger prevents settlement and compromises integrity. | A01 | 3×5 = **15** | High | Mitigate | Immutable cross-region backups (`eu-west-1`) with object lock; tested restores and ledger reconciliation; EDR on admin hosts; network isolation; ransomware playbook. | 2×4 = **8** | Medium | VP Engineering | 2027-03-31 | BASE-04; KP-IRP-001 |
| RSK-09 | **`af-south-1` regional outage.** Loss of primary region halts payments and breaches BoB availability expectations. | A01, A02 | 2×5 = **10** | Medium | Mitigate | Documented DR runbook to `eu-west-1`; defined RTO 4 h / RPO 15 min; semi-annual failover test; data-transfer lawful basis for DR region. | 1×4 = **4** | Low | VP Engineering | 2027-04-30 | BASE-04 |
| RSK-10 | **Snowflake PII exfiltration.** Compromised analytics credentials expose customer PII and fraud data. | PII / analytics | 3×4 = **12** | High | Mitigate | SSO and MFA enforced; network policies; PII masking and tokenisation; minimise data loaded; query-activity monitoring; TPRM and DPA for Snowflake. | 2×3 = **6** | Medium | CISO / Data Lead | 2027-03-31 | GAP-02; POAM-04 |
| RSK-11 | **PAN logging in Datadog.** Cardholder data appears in logs, expanding PCI DSS scope and breach exposure. | A02 | 4×4 = **16** | High | Mitigate | Log scrubbing and masking at source; Datadog sensitive-data scanner; purge affected indexes; code review rule; PCI scope validation. | 1×4 = **4** | Low | VP Engineering / CISO | 2027-01-31 | POAM-06; BASE-03 |
| RSK-12 | **Insider fraudulent merchant onboarding.** Staff onboards sham merchants enabling laundering or fraud. | A01 / FIA | 2×4 = **8** | Medium | Mitigate | Maker-checker onboarding; segregation of duties; risk-based KYB; audit of overrides; AML transaction monitoring alerts. | 1×3 = **3** | Low | Head of Operations / MLRO | 2027-03-31 | BASE-01 |

## 4. Risk Summary

| Rating | Inherent Count | Residual Count |
|---|---|---|
| Critical (20–25) | 4 (RSK-01, 02, 05, 06) | 0 |
| High (12–19) | 6 (RSK-03, 04, 07, 08, 10, 11) | 0 |
| Medium (6–11) | 2 (RSK-09, 12) | 7 (RSK-01, 02, 03, 04, 06, 08, 10) |
| Low (1–5) | 0 | 5 (RSK-05, 07, 09, 11, 12) |

Total risks: 12.

## 5. Risk Acceptance and Governance
- Residual risks at Medium or above are reviewed quarterly by the Audit & Risk Committee.
- Any risk exceeding appetite (High/Critical residual) requires an exception approved by the CISO / Head of GRC and VP Engineering, with Board Audit & Risk Committee notification, in line with KP-POL-001 §7 (90-day maximum exception).
- Risk traceability to gaps and POA&M items is maintained in KP-AUD-001.

## 6. Approval

| Role | Name | Signature / Date |
|---|---|---|
| CISO / Head of GRC | | |
| CEO | | |
| Board Audit & Risk Committee Chair | | |
