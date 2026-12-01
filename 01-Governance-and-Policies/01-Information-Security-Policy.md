# Information Security Policy

**KalahariPay Financial Technologies (Pty) Ltd**

## 1. Document Control

| Attribute | Details |
|---|---|
| Document ID | KP-POL-001 |
| Title | Information Security Policy |
| Version | 1.0 |
| Classification | Internal |
| Owner | CISO / Head of GRC |
| Approver | Board of Directors (via Audit & Risk Committee) |
| Effective Date | 2026-12-01 |
| Review Cycle | Annual, or upon material change |
| Related Documents | KP-IRP-001 (Incident Response Plan), KP-RSK-001 (Risk Register), KP-AUD-001 (Gap Analysis & POA&M), KP-TPRM-001 (TPRM – Smile ID) |

## 2. Purpose

This policy establishes the enterprise information security governance framework for KalahariPay. It protects customer funds, cardholder data, KYC/PII records and platform integrity, and sets the baseline for ISO/IEC 27001:2022 certification and regulatory compliance.

**Framework and regulatory alignment:** NIST CSF 2.0 (enterprise governance baseline); ISO/IEC 27001:2022; PCI DSS v4.0; Botswana Data Protection Act (2018 / 2024 Amendments); South Africa POPIA; Bank of Botswana (BoB) Electronic Payment Services Regulations; FIA AML/CFT Rules.

## 3. Scope

This policy applies to all 145 employees, contractors and third parties who access KalahariPay information or systems. In-scope environments:

| Asset / Environment | Description | Crown Jewel |
|---|---|---|
| AWS `af-south-1` (Cape Town) | Primary production region | — |
| AWS `eu-west-1` (Ireland) | Disaster recovery region | — |
| `cde-eks-cluster` | Cardholder Data Environment (Amazon EKS) | Asset 02 |
| `prod-ledger-rds` | Core ledger PostgreSQL database | Asset 01 |
| `kp-kyc-kyb-s3-prod` | KYC/KYB document vault (400,000+ documents) | Asset 03 |
| `github-terraform-prod` | CI/CD pipeline and production signing keys | Asset 04 |

Third-party platforms (Smile ID, Zendesk, Snowflake, Stripe/banking rails) are in scope through Section 5.8 (TPRM).

## 4. Roles and Responsibilities (RACI)

R = Responsible, A = Accountable, C = Consulted, I = Informed

| Activity | Board | CISO / Head of GRC | VP Engineering | DPO | System Owners |
|---|---|---|---|---|---|
| Approve policy and risk appetite | A | R | C | C | I |
| Maintain policy framework and risk register | I | A/R | C | C | C |
| Implement technical controls | I | A | R | C | R |
| Privacy, retention and DSAR compliance | I | C | C | A/R | R |
| Access reviews (quarterly) | I | A | C | I | R |
| Vulnerability remediation within SLA | I | A | R | I | R |
| Incident response and regulatory notification | I | A | R | R (privacy) | C |
| Vendor onboarding and TPRM | I | A | C | C | R |
| Exception approval | I (reported) | A | C | C | R (requests) |

## 5. Policy Statements

### 5.1 Asset Management
- All information assets must be inventoried with an assigned System Owner and classification (Public, Internal, Confidential, Restricted).
- Crown-jewel assets in Section 3 are classified **Restricted** and reviewed quarterly.
- Data retention schedules are mandatory. KYC/KYB records must be deleted or anonymised when the legal retention period expires (automated S3 lifecycle policies required).

### 5.2 Identity and Access Management (IAM / JIT)
- Access follows least privilege and need-to-know. Workforce SSO and MFA (Okta) are mandatory for all systems.
- Cloud privileged access is granted only **just-in-time (JIT)**, time-bound and approved through AWS IAM Identity Center. Standing administrative or PowerUserAccess in production or staging is prohibited.
- Access reviews are performed quarterly for Restricted assets. Leavers' access is revoked within 24 hours.
- External merchant API access is authenticated through Auth0 with object-level authorisation checks.

### 5.3 Cryptography
- Data in transit is protected with TLS 1.2 or higher. Data at rest is encrypted with AES-256 (AWS KMS/HSM).
- Keys are managed under documented lifecycle procedures, with annual rotation and split-knowledge control for production signing keys.
- Primary Account Numbers (PAN) must never appear in logs, tickets or analytics stores (PCI DSS Req. 3 and 10).

### 5.4 Secure SDLC
- Changes are made through peer-reviewed pull requests with protected branches, signed commits and required status checks.
- SAST, SCA, secret scanning and IaC scanning are mandatory in GitHub Actions. Penetration tests, including authorisation (BOLA/IDOR) testing, are performed at least annually and after major releases.
- Production deployment credentials use short-lived OIDC federation. No long-lived static keys.

### 5.5 Vulnerability Management SLAs

| Severity (CVSS) | Remediation SLA | PCI DSS note |
|---|---|---|
| Critical (9.0–10.0) | 7 days | Internet-facing: 48 hours mitigation |
| High (7.0–8.9) | 30 days | Within 30 days (Req. 6.3.3) |
| Medium (4.0–6.9) | 90 days | — |
| Low (0.1–3.9) | 180 days | — |

Internal and external scans run at least quarterly (PCI DSS Req. 11.3) and after significant change.

### 5.6 Logging and Monitoring
- Security-relevant events (authentication, privilege use, data access, configuration change) are centrally logged in Datadog and AWS CloudTrail.
- Logs are retained for 12 months (3 months immediately available) and protected against tampering to meet BoB audit-trail immutability requirements.
- Detection use cases are reviewed quarterly.

### 5.7 Incident Response
- Incidents are managed under KP-IRP-001. Suspected incidents must be reported to SecOps immediately.
- Regulatory notifications (BoB ≤ 24 hours; Botswana DPA and POPIA ≤ 72 hours; card brands/acquirers ≤ 24 hours; FIA/FIC 24–48 hours) are mandatory.
- The IRP is tested at least annually through a tabletop exercise.

### 5.8 Third-Party Risk Management (TPRM)
- No vendor may process KalahariPay data until a risk-tiering, security due diligence and a signed Data Processing Agreement (DPA) are complete.
- Tier-1 vendors are reassessed annually and monitored continuously. Reference assessment: KP-TPRM-001.
- Cross-border transfers of personal data require a documented lawful basis under the Botswana DPA and POPIA.

## 6. Control Mapping

| Policy Clause | NIST CSF 2.0 | ISO/IEC 27001:2022 (Annex A) | PCI DSS v4.0 | Linked Risk / Gap |
|---|---|---|---|---|
| 5.1 Asset Management | ID.AM-01, ID.AM-02, PR.DS-11 | A.5.9, A.5.12, A.5.13, A.8.10 | 9.4, 12.5.1 | RSK-02, RSK-05 / GAP-03 |
| 5.2 IAM / JIT | PR.AA-01, PR.AA-05 | A.5.15, A.5.18, A.8.2, A.8.5 | 7.2, 8.4, 8.6 | RSK-01 / GAP-01 |
| 5.3 Cryptography | PR.DS-01, PR.DS-02 | A.8.24 | 3.5, 4.2 | RSK-11 |
| 5.4 Secure SDLC | PR.PS-06, ID.RA-01 | A.8.25, A.8.28, A.8.32 | 6.2, 6.3, 6.4 | RSK-04, RSK-07 |
| 5.5 Vulnerability SLAs | ID.RA-01, PR.PS-02 | A.8.8 | 6.3.3, 11.3 | RSK-07 |
| 5.6 Logging | DE.CM-01, DE.AE-02 | A.8.15, A.8.16 | 10.2, 10.3 | RSK-11 |
| 5.7 Incident Response | RS.MA-01, RS.CO-02, RC.RP-01 | A.5.24–A.5.28 | 12.10 | RSK-06 / GAP-04 |
| 5.8 TPRM | GV.SC-01, GV.SC-06 | A.5.19–A.5.22 | 12.8 | RSK-03, RSK-10 / GAP-02 |

## 7. Policy Exceptions

1. Exceptions must be requested in writing by the System Owner, stating business justification, risk, and compensating controls.
2. The CISO / Head of GRC approves exceptions. High or Critical residual risk exceptions also require VP Engineering and Board Audit & Risk Committee notification.
3. **Maximum exception duration is 90 days.** Renewal requires a fresh risk assessment and a documented remediation plan; no more than one renewal is permitted.
4. All exceptions are recorded in the Risk Register (KP-RSK-001) and reviewed monthly. Exceptions cannot waive legal, regulatory or PCI DSS mandatory requirements.

## 8. Enforcement

Violations may result in access revocation and disciplinary action up to dismissal, contract termination, and, where applicable, referral to law enforcement or regulators. Employees must report suspected violations without fear of retaliation.

## 9. Review and Revision History

| Version | Date | Author | Description |
|---|---|---|---|
| 1.0 | 2026-12-01 | CISO / Head of GRC | Initial release |

## 10. Approval

| Role | Name | Signature / Date |
|---|---|---|
| Board of Directors (Chair, Audit & Risk Committee) | | |
| CISO / Head of GRC | | |
| VP Engineering | | |
| Data Protection Officer | | |
