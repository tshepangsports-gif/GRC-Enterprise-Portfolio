Company Overview: KalahariPay Financial Technologies (Pty) Ltd
| Attribute | Details |
|---|---|
| Company Name | KalahariPay Financial Technologies (Pty) Ltd ("KalahariPay") |
| Industry | B2B2C FinTech / Cross-Border Payment Processing & Digital Wallet Infrastructure |
| Headquarters | Gaborone, Botswana (with regional operations in Johannesburg, South Africa) |
| Company Size | 145 Employees (45 Engineering/DevOps, 30 Operations/Support, 25 Sales/Partnerships, 45 Corporate/Legal/Finance) |
| Stage & Maturity | Series B Growth Stage — rapid feature deployment, transitioning from ad-hoc security controls to formal enterprise governance |
| Business Model | Provides white-label mobile wallet APIs and merchant payment gateways for retail enterprises and micro-lenders across Southern Africa |
| Core Technology Stack | This architecture provides concrete assets for your risk register, access control policies, and vendor assessments. |
 * Cloud Infrastructure: AWS (Primary region: af-south-1 Cape Town; Disaster Recovery backup region: eu-west-1 Ireland).
 * Compute & Containers: Amazon EKS (Kubernetes) running containerized Go and Node.js microservices; AWS Lambda for event-driven webhook processing.
 * Data Storage:
   * Amazon RDS (PostgreSQL): Stores transactional ledgers, merchant profiles, and encrypted customer PII.
   * Amazon S3: Stores KYC, audit logs, and daily database snapshots.
 * Identity & Access Management (IAM): Okta for workforce SSO and MFA; AWS IAM Identity Center for cloud infrastructure access; Auth0 for external merchant API authentication.
 * CI/CD & DevSecOps: GitHub Enterprise Cloud, GitHub Actions, Terraform (Infrastructure as Code), Docker Hub, and Datadog for SIEM/log aggregation.
 * Critical Third-Party Vendors (for TPRM):
   * Stripe / Local Banking Rails: Settlement and clearing partners.
   * Smile ID: Automated biometric KYC verification API.
   * Zendesk: Customer and merchant support ticketing (handles sensitive user disputes).
   * Snowflake: Cloud data warehouse for business intelligence and fraud analytics.
Regulatory & Compliance Scope
Because KalahariPay processes card data, holds customer funds, and operates across borders, it sits under multiple overlapping compliance obligations:
 * Primary Security Frameworks (Portfolio Anchors):
   * NIST CSF 2.0: Adopted as the overarching enterprise cybersecurity governance and risk management baseline.
   * ISO/IEC 27001:2022: Pursuing certification within 12 months to win Tier-1 commercial bank partnerships.
 * Mandatory Regulatory & Industry Standards:
   * PCI DSS v4.0 (Level 2 Merchant / Service Provider): Applicable to all microservices and cardholder data environments (CDE) handling payment card tokenization and routing.
   * Botswana Data Protection Act (2018 / 2024 Amendments) & South Africa POPIA: Governs cross-border transfer, consent, retention, and breach notification rules for customer PII and KYC records.
   * Bank of Botswana (BoB) Electronic Payment Services Regulations & Financial Intelligence Agency (FIA) AML/CFT Rules: Mandates transaction monitoring, audit trail immutability, and strict incident reporting timelines (24-hour notification for critical service disruptions).
Critical Information Assets ("Crown Jewels")
Use these four tier-1 assets as the focal points when scoring impact in your Risk Register:
 * Asset 01: Core Ledger Database (prod-ledger-rds) — Contains real-time account balances, settlement records, and merchant payout schedules. Primary Risk: Integrity tampering or ransomware encryption.
 * Asset 02: Cardholder Data Environment (cde-eks-cluster) — Segmented Kubernetes namespace handling payment card ingestion and HSM encryption calls. Primary Risk: Memory-scraping malware or unauthenticated API exposure.
 * Asset 03: KYC Document Vault (kp-kyc-kyb-s3-prod) — S3 bucket holding over 400,000 high-resolution ID documents and corporate registration certificates. Primary Risk: Misconfigured bucket permissions or compromised IAM credentials leading to mass data exfiltration.
 * Asset 04: Production Signing Keys & CI/CD Pipeline (github-terraform-prod) — Automated deployment pipeline with administrative AWS IAM roles. Primary Risk: Supply chain compromise or malicious code injection.
Current Pain Points (Built-In Audit Findings)
To make your Gap Analysis and POA&M realistic, seed your company with these 4 intentional weaknesses:
 * Finding 1 (Access Control): Developers currently retain persistent PowerUserAccess in AWS staging and production environments during on-call rotations rather than using just-in-time (JIT) privileged access.
 * Finding 2 (Vendor Risk): Smile ID and Zendesk were onboarded rapidly during product launch without formal security questionnaires or signed Data Processing Agreements (DPAs).
 * Finding 3 (Data Retention): KYC documents in S3 have no automated lifecycle deletion policy, violating data minimization rules under POPIA and the Botswana Data Protection Act.
 * Finding 4 (Incident Response): Engineering has technical runbooks for server outages, but there is no unified Incident Response Plan defining legal/regulatory notification workflows for a data breach.
