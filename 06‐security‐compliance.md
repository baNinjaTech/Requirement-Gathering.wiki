# 06 — Security & Compliance Requirements

## 1. Regulatory context (product positioning)

VerifyChain supports customer **KYC** and business **KYB** workflows. It is a **verification tool**, not a licensed bank. Customers remain responsible for regulatory filing; we provide audit-friendly evidence.

Reference frameworks (inform design, not legal advice):

- FATF customer due diligence principles  
- GDPR (EU personal data)  
- SOC 2 Type II (enterprise sales path)  

## 2. Data classification

| Class | Examples | Controls |
|-------|----------|----------|
| **Restricted** | Government IDs, tax docs | Encrypt, strict RBAC, no chain |
| **Confidential** | Risk scores, fraud signals | Encrypt, tenant isolation |
| **Internal** | Aggregated metrics | Dashboard only |
| **Public** | Marketing site | N/A |

## 3. Security controls (MVP)

| Control | Requirement |
|---------|-------------|
| Encryption in transit | TLS 1.2+ |
| Encryption at rest | S3 SSE-KMS, RDS encryption, MongoDB encryption |
| Authentication | bcrypt/argon2 passwords; optional MFA Enterprise |
| Authorization | RBAC on every endpoint |
| Tenant isolation | Row-level `organization_id` mandatory |
| Secrets | AWS Secrets Manager; no secrets in repo |
| Upload safety | MIME validation, size limits, malware scan hook |
| Audit logging | All decisions and downloads logged |
| Blockchain | Hashes only; no PII on ledger |

## 4. Identity & access

- Session timeout: 30 minutes idle (configurable Enterprise)  
- Failed login lockout after 5 attempts  
- API keys: scoped, rotatable, last-used timestamp  
- Auditor role: read-only, export audited  

## 5. Privacy

- Data Processing Agreement template for Enterprise  
- Right to erasure workflow (post-MVP sprint)  
- Subprocessors list: AWS, OpenAI/Anthropic, etc.  
- LLM: prefer OCR text over raw images when possible  

## 6. Compliance monitoring (product)

- Dashboard fraud alerts  
- Report exports for officers  
- Immutable `audit_events` + blockchain proofs for auditors  

## 7. Penetration testing

- Internal checklist week 14  
- External pentest before first Enterprise pilot (recommended)  

## 8. Incident response

- Severity definitions (P1–P4)  
- 72-hour breach notification process (GDPR-aligned)  
- Runbook: revoke API keys, rotate secrets, preserve logs  

## Related

- [08-blockchain-requirements.md](./08-blockchain-requirements.md)  
- [NDA/](../NDA/)