# Enterprise Incident Response Plan

**KalahariPay Financial Technologies (Pty) Ltd**

## 1. Document Control

| Attribute | Details |
|---|---|
| Document ID | KP-IRP-001 |
| Title | Enterprise Incident Response Plan |
| Version | 1.0 |
| Classification | Internal – Restricted |
| Owner | CISO / Head of GRC |
| Approver | Board Audit & Risk Committee |
| Effective Date | 2026-12-01 |
| Review Cycle | Annual and after every SEV-1/SEV-2 incident |
| Parent Policy | KP-POL-001 (Information Security Policy), Section 5.7 |
| Closes | GAP-04 (NIST CSF RS.CO-02); mitigates RSK-06 via POAM-03 |

**Alignment:** NIST SP 800-61 Rev. 2; NIST CSF 2.0 (RS.MA, RS.AN, RS.CO, RS.MI, RC.RP, RC.CO); ISO/IEC 27001:2022 (A.5.24–A.5.28); PCI DSS v4.0 Req. 12.10.

## 2. Purpose and Scope

This plan defines how KalahariPay detects, responds to, reports and recovers from security and privacy incidents. It adds the unified legal and regulatory notification workflow that was missing from existing engineering outage runbooks (Finding 4). It covers `cde-eks-cluster`, `prod-ledger-rds`, `kp-kyc-kyb-s3-prod`, `github-terraform-prod`, AWS `af-south-1` / `eu-west-1`, and third-party platforms (Smile ID, Zendesk, Snowflake, Stripe/banking rails).

## 3. CSIRT Roles and Responsibilities

| Role | Assigned To | Responsibilities |
|---|---|---|
| Incident Commander (IC) | CISO / Head of GRC (alternate: VP Engineering) | Overall authority; declares severity; approves containment, escalation and notifications |
| Technical Lead | Senior SRE / Platform Lead | Directs technical investigation, containment, eradication and recovery |
| SecOps Lead | Security Operations Lead | Triage, detection tuning, log analysis (Datadog, CloudTrail), threat intelligence, forensic evidence acquisition |
| Legal / Privacy Lead | General Counsel with DPO | Assesses legal obligations; decides and files regulatory notifications; privilege and data-subject communication |
| Communications Lead | Head of Corporate Communications | Internal, customer, partner, bank and media messaging; approves all external statements |
| Scribe | GRC Analyst | Maintains the timestamped incident log, decisions, actions and evidence register |

On-call rotation and contact tree are maintained in the SecOps runbook. An out-of-band channel (not dependent on Okta, Slack or primary AWS) must be available.

## 4. Severity Classification Matrix

| Severity | Definition / Examples | Response SLA | Update Cadence | Escalation | Post-Incident Review |
|---|---|---|---|---|---|
| **SEV-1 Critical** | Confirmed breach of cardholder data, KYC vault or PII; ledger integrity compromise or ransomware on `prod-ledger-rds`; payment outage > 30 min; CI/CD signing key compromise | Acknowledge ≤ 15 min; CSIRT assembled ≤ 1 hour | Every 1 hour | CEO, Board, Legal, BoB (≤ 24 h) | Within 5 business days |
| **SEV-2 High** | Suspected data exposure; privileged credential compromise; partial service degradation; exploited high-severity vulnerability | Acknowledge ≤ 30 min; CSIRT ≤ 4 hours | Every 4 hours | CISO, VP Engineering, DPO | Within 10 business days |
| **SEV-3 Medium** | Contained malware on single endpoint; policy violation with limited impact; failed intrusion attempts | Acknowledge ≤ 4 hours; resolve ≤ 3 days | Daily | SecOps Lead | Within 30 days |
| **SEV-4 Low** | Phishing report with no click-through; minor policy deviation; informational event | Acknowledge ≤ 1 business day | Weekly summary | SecOps | Trend review quarterly |

Severity is re-evaluated continuously. Any incident involving personal data or cardholder data is automatically a minimum of SEV-2 until the Legal / Privacy Lead confirms otherwise.

## 5. Incident Response Lifecycle (NIST SP 800-61 Rev. 2)

### Phase 1 – Preparation (NIST CSF: GV, ID, PR)
- Maintain this plan, contact tree, playbooks (ransomware, data exfiltration, credential compromise, supply chain, BOLA/API abuse, vendor breach) and legal notification templates.
- Run an annual tabletop exercise and a technical simulation; track findings to closure.
- Ensure logging coverage in Datadog and CloudTrail, with immutable log storage in S3.

### Phase 2 – Detection and Analysis (DE.AE, RS.AN)
1. Detect via Datadog SIEM alerts, GuardDuty, vendor notices, employee reports or merchant complaints.
2. SecOps triages, validates, classifies severity, and opens an incident record.
3. The Scribe starts the timeline; the IC declares the incident and convenes the CSIRT.
4. Establish scope, affected data subjects and data categories, and whether PAN or personal data is involved. **The regulatory clock starts when the organisation becomes aware of a reasonable suspicion.**

### Phase 3 – Containment, Eradication and Recovery (RS.MI, RC.RP)
- **Containment:** isolate affected workloads (security groups, Kubernetes network policies), revoke or rotate credentials, disable compromised IAM roles, block bucket public access, snapshot evidence before changes.
- **Eradication:** remove malware and persistence, patch vulnerabilities, rebuild from trusted Terraform and images.
- **Recovery:** restore from verified backups (or `eu-west-1` DR), validate ledger integrity by reconciliation, monitor enhanced for 14 days, and obtain IC sign-off for return to normal operations.

### Phase 4 – Post-Incident Activity (RS.AN, ID.IM)
- Conduct a blameless lessons-learned review within the SLA in Section 4.
- Update the Risk Register (KP-RSK-001), Gap/POA&M (KP-AUD-001), playbooks and detections.
- Submit final reports to regulators where required and brief the Board.

## 6. Forensic Chain of Custody

1. **Identification and collection:** capture volatile data first, then disk snapshots (EBS/RDS), CloudTrail, VPC Flow Logs, Datadog logs and GitHub audit logs. Use read-only, write-once evidence storage in a dedicated forensic AWS account.
2. **Integrity:** compute SHA-256 hashes at acquisition, record them in the evidence register, and verify on every transfer.
3. **Documentation:** each item records ID, description, source, collector, date/time (UTC), hash, storage location and purpose.
4. **Transfer log:** every handover records releasing and receiving persons, time, reason and signatures.
5. **Storage and access:** encrypted with KMS, least-privilege access, all access logged.
6. **Retention and disposal:** retained until legal proceedings and regulatory inquiries conclude (minimum 12 months), then securely destroyed with Legal approval.
7. External forensic firms are engaged under pre-agreed retainers and NDAs via Legal to preserve privilege.

## 7. Regulatory Breach Notification Matrix

| Regulator / Party | Legal Basis | Trigger | Deadline | Owner | Method / Content |
|---|---|---|---|---|---|
| Bank of Botswana (BoB) | Electronic Payment Services Regulations | Critical service disruption or security incident affecting payment services or customer funds | **≤ 24 hours** | IC / Legal Lead | Formal notification to BoB payments oversight; nature, impact, mitigation, contact |
| Botswana Information and Data Protection regulator | Botswana Data Protection Act (2018 / 2024) | Personal data breach likely to harm data subjects | **≤ 72 hours** | DPO / Legal Lead | Written notice: nature, categories, approximate counts, consequences, measures |
| South Africa Information Regulator (and data subjects) | POPIA Sec. 22 | Reasonable grounds to believe personal information was accessed or acquired by an unauthorised person | **≤ 72 hours** (as soon as reasonably possible) | DPO / Legal Lead | Notify the Regulator and affected data subjects in writing |
| FIA / FIC (AML/CFT) | FIA AML/CFT Rules | Incident affecting transaction monitoring, AML records, or suspected financial crime | **24–48 hours** | Legal Lead / MLRO | Incident report; Suspicious Transaction Report where applicable |
| Card Brands and Acquirers | PCI DSS v4.0 12.10; brand rules | Suspected or confirmed compromise of cardholder data | **≤ 24 hours** | IC / Legal Lead | Notify acquirer/brands; engage PFI if required |
| Affected customers / merchants / bank partners | Contract; DPA | Confirmed impact | Per contract; without undue delay | Comms Lead | Approved templates |

**Rules:** where multiple jurisdictions apply, the shortest deadline governs. An initial notification may be filed with partial information and updated. Legal / Privacy Lead must document the notification decision, including decisions not to notify. Confirm current deadlines with counsel before filing, as regulations may be amended.

## 8. Communication Principles
- Only the Communications Lead issues external statements, approved by Legal.
- Use need-to-know distribution and the out-of-band channel for SEV-1/SEV-2.
- Vendor-originated breaches (Smile ID, Zendesk, Snowflake) follow this plan; DPAs must require vendor notification within 24 hours (see KP-TPRM-001).

## 9. Testing and Maintenance
- Annual tabletop (including a simulated BoB 24-hour notification) and after major architecture change.
- Metrics: MTTD, MTTR, notification timeliness, and exercise findings closed.

## 10. Traceability

| Item | Link |
|---|---|
| Risks | RSK-02, RSK-04, RSK-06, RSK-08, RSK-10 |
| Gap | GAP-04 (RS.CO-02) |
| POA&M | POAM-03 |
| Policy | KP-POL-001 §5.7 |

## 11. Approval

| Role | Name | Signature / Date |
|---|---|---|
| CISO / Head of GRC | | |
| General Counsel / DPO | | |
| VP Engineering | | |
| Board Audit & Risk Committee Chair | | |
