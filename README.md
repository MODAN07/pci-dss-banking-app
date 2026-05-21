PCI DSS-Compliant Online Banking Application Security Project 🏦
> Designed and secured an online banking application infrastructure deployed across Microsoft Azure and Google Cloud Platform — implementing PCI DSS compliance controls for financial and payment workloads.
![Azure](https://img.shields.io/badge/Cloud-Azure-0078D4?style=flat&logo=microsoftazure)
![GCP](https://img.shields.io/badge/Cloud-GCP-4285F4?style=flat&logo=googlecloud)
![Terraform](https://img.shields.io/badge/IaC-Terraform-7B42BC?style=flat&logo=terraform)
![PCI DSS](https://img.shields.io/badge/Compliance-PCI_DSS-blue?style=flat)
---
📌 Overview
This project covers the security architecture and cloud infrastructure for a PCI DSS-compliant online banking application spanning Azure and GCP. The focus was on protecting cardholder data environments (CDE), enforcing access controls, hardening network perimeters, and implementing continuous monitoring — all aligned to PCI DSS v4.0 requirements.
---
🏗️ Architecture
```
                        Internet
                           │
              ┌────────────┴─────────────┐
              │                          │
         Azure WAF                  Cloud Armor
         (Front-end)                (API layer)
              │                          │
   ┌──────────▼──────────┐    ┌──────────▼──────────┐
   │      Azure           │    │        GCP           │
   │                      │    │                      │
   │  ┌────────────────┐  │    │  ┌────────────────┐  │
   │  │  Web Tier       │  │    │  │  API / Backend  │  │
   │  │  (App Service)  │  │◄──►│  │  (Cloud Run)    │  │
   │  └────────────────┘  │    │  └────────────────┘  │
   │                      │    │                      │
   │  ┌────────────────┐  │    │  ┌────────────────┐  │
   │  │  Azure SQL DB   │  │    │  │  Cloud SQL      │  │
   │  │  (CDE — Enc)   │  │    │  │  (Encrypted)    │  │
   │  └────────────────┘  │    │  └────────────────┘  │
   │                      │    │                      │
   │  Azure Key Vault     │    │  GCP Secret Manager  │
   │  Azure Defender      │    │  Security Command    │
   │  Sentinel (SIEM)     │    │  Center              │
   └──────────────────────┘    └──────────────────────┘

         Monitoring: Azure Monitor + GCP Cloud Logging
         Audit Logs: Retained per PCI DSS (1 year online, 3 year archive)
```
---
🔐 PCI DSS Requirements Addressed
Requirement 1 — Network Security Controls
Control	Azure	GCP
Network segmentation	VNet + NSGs	VPC + Firewall Rules
CDE isolation	Dedicated subnet, no public IP	Private Service Connect
WAF	Azure Application Gateway WAF	Cloud Armor (OWASP rules)
Deny-all default	NSG default deny inbound	GCP implied deny rule
Requirement 2 — Secure Configurations
All default passwords changed before deployment
Unnecessary services and ports disabled on all instances
Hardening standards applied: CIS Benchmarks for Azure and GCP
Terraform enforces baseline config — manual changes trigger drift alerts
Requirement 3 — Protect Stored Cardholder Data
Control	Implementation
Encryption at rest	Azure SQL TDE + GCP Cloud SQL CMEK
Key management	Azure Key Vault + GCP KMS — 90-day rotation
Data masking	PAN masked in logs — only last 4 digits visible
No unnecessary data retention	Data minimisation policy enforced
Requirement 4 — Encryption in Transit
TLS 1.2+ enforced on all endpoints (TLS 1.0/1.1 disabled via policy)
mTLS between internal microservices
No cardholder data transmitted over unencrypted channels
Requirement 6 — Secure Systems and Software
Control	Implementation
Vulnerability management	Microsoft Defender for Cloud + GCP SCC
Patch management	Auto-patching enabled for OS and dependencies
WAF rules	Updated regularly — OWASP Core Rule Set
Secure SDLC	DevSecOps pipeline with SAST, DAST, IaC scanning
Requirement 7 — Restrict Access by Business Need
Azure RBAC + GCP IAM — least-privilege custom roles
No standing privileged access — JIT (Just-In-Time) access for admin tasks
Service-to-service auth via Managed Identity (Azure) and Workload Identity (GCP)
No shared accounts — all access individually attributed
Requirement 8 — Identify Users and Authenticate
MFA enforced for all users accessing the CDE
Strong password policy (min 12 characters, complexity required)
Service accounts use certificates/tokens — no passwords
Session timeout — 15 minutes idle for CDE access
Requirement 10 — Log and Monitor
Log Type	Retention	Storage
Admin activity	1 year online, 3 year archive	Azure Monitor + GCS
CDE access	1 year online, 3 year archive	Log Analytics + BigQuery
Security events	1 year online	Sentinel + SIEM
Failed access attempts	1 year	Centralised log sink
Requirement 11 — Test Security
Quarterly internal vulnerability scans (OpenVAS)
Annual penetration test simulation in lab environment
File integrity monitoring via Azure Defender + GCP SCC
Continuous IaC scanning — Checkov in CI pipeline
Requirement 12 — Security Policies
Documented security policies for CDE access
Incident response procedures defined
Third-party vendor risk assessed before integration
---
🛠️ Technologies Used
Azure: App Service, Azure SQL, Azure Key Vault, Azure Application Gateway (WAF), Virtual Network, NSGs, Azure Monitor, Microsoft Defender for Cloud, Microsoft Sentinel
GCP: Cloud Run, Cloud SQL, GCP KMS, Secret Manager, Cloud Armor, VPC, Cloud Logging, Security Command Center, BigQuery (audit logs)
DevSecOps: Terraform, Docker, GitHub Actions, Checkov (IaC scan), OWASP ZAP (DAST), Bandit (SAST)
---
⚙️ DevSecOps Pipeline
```
Code Push
    │
    ├── Checkov (IaC scan — blocks on PCI-critical findings)
    ├── Bandit (SAST — Python code)
    ├── Terraform Plan + Apply
    ├── OWASP ZAP (DAST — post-deploy)
    └── Compliance report generated
```
---
📋 PCI DSS Compliance Checklist
[x] Network segmentation — CDE isolated from all other systems
[x] Cardholder data encrypted at rest (CMEK)
[x] TLS 1.2+ enforced end-to-end
[x] No PANs stored beyond business necessity
[x] WAF active on all public-facing endpoints
[x] MFA enforced for all CDE access
[x] Least-privilege IAM across Azure and GCP
[x] Audit logs retained per PCI DSS requirements
[x] Vulnerability scanning in CI pipeline
[x] Security monitoring — Sentinel + Security Command Center
---
📚 Lessons Learned
Multi-cloud PCI DSS compliance requires mapping each requirement to both platforms separately — what satisfies a control in Azure doesn't automatically satisfy it in GCP
Azure Key Vault and GCP KMS have different key rotation mechanisms — automate both independently
JIT admin access in Azure Defender significantly reduces the CDE attack surface — worth implementing early
Sentinel + GCP Cloud Logging integration requires a custom connector — document the setup carefully
Checkov has dedicated PCI DSS check mappings — run with `--framework terraform --check PCI_DSS` for targeted results
---
👤 Author
Moses Gnamisan Daniel — Cloud Security & DevSecOps Engineer
![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin)
![Portfolio](https://img.shields.io/badge/Portfolio-000000?style=flat)
