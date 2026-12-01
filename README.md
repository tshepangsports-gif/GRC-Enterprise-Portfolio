# Enterprise Governance, Risk & Compliance (GRC) Portfolio
### End-to-End Security Governance, Risk Management & Regulatory Readiness for FinTech

![Framework](https://img.shields.io/badge/Framework-NIST_CSF_2.0-blue?style=flat-square)
![Standard](https://img.shields.io/badge/Standard-ISO%2FIEC_27001%3A2022-0052CC?style=flat-square)
![Compliance](https://img.shields.io/badge/Compliance-PCI_DSS_v4.0_%7C_POPIA_%7C_Botswana_DPA-2EA44F?style=flat-square)
![Status](https://img.shields.io/badge/Portfolio_Status-Complete-success?style=flat-square)

---

## Executive Summary

This repository demonstrates practical, end-to-end **Governance, Risk, and Compliance (GRC)** engineering applied to a realistic, high-growth cross-border FinTech organization: **KalahariPay Financial Technologies (Pty) Ltd ("KalahariPay")**.

Rather than presenting isolated templates, every artifact in this portfolio is **cross-mapped and traceable**—connecting executive policy mandates (`KP-POL-001`), qualitative risk scoring (`KP-RSK-001`), internal audit findings (`KP-AUD-001`), statutory breach notification workflows (`KP-IRP-001`), and third-party vendor due diligence (`KP-TPRM-001`).

### Organizational Context at a Glance
*   **Entity:** KalahariPay Financial Technologies (Pty) Ltd (Series B B2B2C Payment Gateway & Digital Wallet Provider)
*   **Footprint:** Headquartered in Gaborone, Botswana, with regional operations in Johannesburg, South Africa (145 employees)
*   **Cloud & Tech Stack:** AWS (`af-south-1` Primary / `eu-west-1` DR), Amazon EKS (Kubernetes), RDS PostgreSQL, Amazon S3, Okta SSO, Terraform, GitHub Enterprise, Datadog SIEM
*   **Regulatory & Framework Scope:** **NIST CSF 2.0**, **ISO/IEC 27001:2022**, **PCI DSS v4.0**, **Botswana Data Protection Act**, **South Africa POPIA**, and **Bank of Botswana (BoB)** Electronic Payment Services Regulations

---

## GRC Traceability & Incident Escalation Architecture

The diagram below illustrates how KalahariPay's governance lifecycle links risk identification to remediation, alongside the mandatory statutory escalation workflow during a critical security event:

```mermaid
flowchart TD
    subgraph GRC_Cycle ["1. Continuous GRC Governance Loop"]
        A["<b>Company Profile & Crown Jewels</b><br/>AWS EKS, RDS Ledger, KYC S3 Vault"] --> B["<b>Governance Policies</b><br/>KP-POL-001 & KP-IRP-001"]
        B --> C["<b>Enterprise Risk Register</b><br/>12 Scenarios | 5x5 Matrix (KP-RSK-001)"]
        C --> D["<b>NIST CSF 2.0 Gap Analysis</b><br/>Maturity 2.1 -> 3.2 (KP-AUD-001)"]
        D --> E["<b>POA&M & TPRM Remediation</b><br/>JIT Access, S3 Lifecycle, Smile ID DPA"]
        E -.->|"Residual Risk Reduction"| C
    end

    subgraph IR_Flow ["2. SEV-1 Incident & Regulatory Notification Flow"]
        F["<b>SEV-1 Alert Detected</b><br/>Datadog SIEM / GuardDuty"] --> G["<b>CSIRT Convened (≤ 15m)</b><br/>CISO, DPO, VP Eng, Legal"]
        G --> H["<b>Containment & Forensics</b><br/>Isolate Pods, Snapshot, SHA-256 Hash"]
        H --> I{"<b>Statutory Breach Triggers</b>"}
        I -->|"Payment Outage / Funds"| J["<b>Bank of Botswana & Acquirers</b><br/>Mandatory Notice ≤ 24 Hours"]
        I -->|"Customer PII / KYC Leak"| K["<b>Botswana DPA & SA POPIA</b><br/>Mandatory Notice ≤ 72 Hours"]
    end

    style GRC_Cycle fill:#f8fafc,stroke:#334155,stroke-width:1px
    style IR_Flow fill:#fef2f2,stroke:#991b1b,stroke-width:1px

GRC-Enterprise-Portfolio/
├── README.md                                                     # Executive overview & architecture (You are here)
├── COMPANY-PROFILE.md                                            # Organizational scope, AWS stack & crown jewel assets
├── 01-Governance-and-Policies/
│   ├── 01-Information-Security-Policy.md                         # Enterprise ISMS charter (KP-POL-001)
│   └── 02-Enterprise-Incident-Response-Plan.md                   # CSIRT roles, severity matrix & breach SLAs (KP-IRP-001)
├── 02-Risk-Assessments/
│   └── 01-Enterprise-Risk-Register.md                            # 12-scenario 5x5 risk register & treatments (KP-RSK-001)
├── 03-Compliance-Audits/
│   └── 01-NIST-CSF-2.0-Gap-Analysis-and-POAM.md                  # Readiness scoring & remediation roadmap (KP-AUD-001)
└── 04-Vendor-Risk-Management/
    └── 01-TPRM-Assessment-Smile-ID.md                            # Tier-1 vendor review, SOC 2 CUECs & DPA conditions (KP-TPRM-001)


