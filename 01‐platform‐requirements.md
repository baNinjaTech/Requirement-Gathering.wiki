# 01 — Platform Requirements (Product)

## 1. Product vision

VerifyChain replaces manual document review during onboarding. Organizations upload KYC (individual) and KYB (business) documents; the platform returns structured data, validation results, fraud and risk scores, and an immutable audit trail suitable for regulators and internal audit.

## 2. In scope / out of scope

### In scope (MVP)

- Multi-tenant SaaS with role-based access  
- Document upload and storage (encrypted)  
- OCR and AI extraction  
- Identity validation rules  
- Fraud risk score and business risk score  
- Hyperledger Fabric audit anchoring  
- Compliance dashboard and CSV/PDF reports  
- Subscription plans with usage metering  

### Out of scope (initial release)

- Payment processing, wallets, or card issuing  
- Full core banking (accounts, ledger)  
- Storing document binaries on blockchain  
- Public cryptocurrency networks as system of record  

## 3. Functional requirements by feature

### 3.1 User management

**Roles:** Admin, Compliance Officer, Business User, Auditor  

| Capability | Admin | Compliance | Business | Auditor |
|------------|:-----:|:----------:|:--------:|:-------:|
| Manage users | ✓ | — | — | — |
| Configure tenant | ✓ | — | — | — |
| Upload documents | ✓ | ✓ | ✓ | — |
| Approve/reject cases | ✓ | ✓ | — | — |
| View dashboard | ✓ | ✓ | ✓ | ✓ |
| View blockchain proofs | ✓ | ✓ | — | ✓ |
| Export audit logs | ✓ | ✓ | — | ✓ |

**Requirements:**

- Registration (invite-based default; self-serve optional per tenant)  
- Login with secure session or JWT + refresh  
- Password policy and account lockout  
- Email verification (recommended)  
- Role assignment only by Admin  

### 3.2 Document upload

**Individual KYC**

- Passport  
- Driver's license  
- National ID  

**Business KYC (KYB)**

- Certificate of incorporation  
- Business license  
- Tax registration  
- Articles of organization  

**Formats:** PDF, JPG, PNG  

**Rules:**

- Max file size configurable (default 25 MB)  
- Compute **SHA-256** at ingest (used for blockchain + duplicate fraud signal)  
- Store in **AWS S3** with SSE-KMS; never on chain  
- Tag each file: `case_id`, `document_type`, `uploader_id`, `uploaded_at`  

### 3.3 AI document processing (OCR)

**Providers (implement one, abstract others):**

- AWS Textract (recommended primary)  
- Google Document AI  
- Azure Document Intelligence  

**Extract minimum fields:**

| Field | Individual | Business |
|-------|:----------:|:--------:|
| Full name | ✓ | — |
| Address | ✓ | ✓ |
| Date of birth | ✓ | — |
| Document / ID number | ✓ | — |
| Company name | — | ✓ |
| Registration number | — | ✓ |
| Issue / expiry dates | ✓ | ✓ |
| Country | ✓ | ✓ |

**Processing:** asynchronous job queue; statuses `pending` → `processing` → `completed` | `failed`.

### 3.4 Identity validation

| Check | Description |
|-------|-------------|
| Expired documents | `expiry_date < today` → fail or review |
| Missing fields | Per document-type schema |
| Data consistency | Cross-document within same case |

**Example — match success:**

| Document | Field | Value |
|----------|-------|-------|
| Passport | Name | John Smith |
| Business registration | Owner | John Smith |

Output: `validation_status`: `passed` | `failed` | `needs_review` + issue list.

### 3.5 AI fraud detection

**Detect (MVP heuristics + LLM; Phase 2 ML model):**

- Fake / forged documents  
- Edited PDFs (metadata, incremental updates)  
- Manipulated images  
- Same document hash across multiple accounts  
- Mismatched addresses  
- High-risk country lists (configurable)  

**Output example:**

```
Fraud Risk: 82%
Level: High
Signals: DUPLICATE_DOCUMENT_HASH, PDF_EDIT_METADATA
Explanation: (LLM-generated narrative)
```

High fraud → auto-route to Compliance Officer queue.

### 3.6 Business risk scoring

- **Score:** 0–100 (higher = more risk)  
- **Labels:** Low / Medium / High (configurable thresholds)  

**Factors:**

- Document validity outcome  
- Business age (incorporation date)  
- Industry risk tier  
- Location / country risk  
- Historical behavior (rejections, velocity)  

**Example:**

```
Risk Score: 28
Status: Low Risk
```

### 3.7 Blockchain audit trail

**On-chain only:**

| Field | Example |
|-------|---------|
| Document hash | SHA-256 hex |
| Timestamp | ISO-8601 / block time |
| Verification result | `approved` \| `rejected` |
| Verifier ID | User or system ID |
| Case reference | Off-chain UUID |

**Benefits:** tamper-evident history, compliance proof, independent audit.

**Network:** Hyperledger Fabric (private, permissioned, no cryptocurrency required).

### 3.8 Compliance dashboard

**Metrics:**

- Total verifications (daily / monthly)  
- Verified vs rejected counts  
- Risk distribution (low / medium / high)  
- Open fraud alerts  

**Charts:**

- Daily verifications (time series)  
- Monthly approvals vs rejections  
- Fraud score trends  

**Exports:** CSV and PDF reports (Professional+).

## 4. Case lifecycle

```
draft
  → documents_uploaded
  → processing (OCR)
  → validation_complete
  → risk_scored
  → pending_review (optional)
  → approved | rejected
  → blockchain_anchored
  → closed
```

Every transition logs: actor, timestamp, reason code.

## 5. SaaS plans (product)

| Plan | Verifications/mo | Highlights |
|------|------------------|------------|
| **Starter** | 100 | Basic AI checks |
| **Professional** | 1,000 | Fraud detection, compliance reports |
| **Enterprise** | Unlimited* | API, custom workflows, SSO |

*Contractual fair use.

## 6. Non-functional (product-level)

- Tenant data isolation  
- GDPR-ready deletion workflow (roadmap post-MVP)  
- 99.5% uptime target for MVP production  
- Audit logs retained minimum 12 months (Professional)  

## 7. Acceptance criteria (platform MVP)

1. Business User completes upload for individual + business case.  
2. System shows extracted fields with confidence scores.  
3. Cross-name validation visible as pass/fail.  
4. Fraud and risk scores displayed with explanations.  
5. Compliance Officer approves; Auditor sees blockchain tx + hash verification.  
6. Dashboard reflects case within 60 seconds of decision.  

## Related

- [02-technical-requirements.md](./02-technical-requirements.md)  
- [03-ui-ux-requirements.md](./03-ui-ux-requirements.md)  
- [10-timeline-milestones.md](./10-timeline-milestones.md)