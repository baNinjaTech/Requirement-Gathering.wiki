# 00 — Executive Summary

## Product name (working)

**VerifyChain** — AI-Powered KYC & Business Verification Platform

## One-sentence pitch

When a company onboards a customer, vendor, or partner, they upload documents to VerifyChain; we **extract**, **validate**, **score risk**, **detect fraud**, and **anchor proofs on a private blockchain**—then deliver compliance-ready reports.

## The problem

Manual KYC/KYB is slow, inconsistent, and hard to audit. Regulated industries need speed **and** defensible records.

## The solution

| Step | Capability |
|------|------------|
| 1 | Document upload (individual + business types) |
| 2 | OCR + AI field extraction |
| 3 | Identity validation (expiry, consistency, cross-doc match) |
| 4 | Fraud detection (signals + score 0–100%) |
| 5 | Business risk scoring (0–100) |
| 6 | Blockchain audit trail (SHA-256 hash, timestamp, result, verifier) |
| 7 | Compliance dashboard + exports |

**Documents never go on-chain** — only cryptographic hashes and verification metadata.

## Why this project is compelling (for builders)

- **Recurring SaaS** — Starter / Professional / Enterprise tiers  
- **Enterprise buyers** — banks, FinTech, insurance, lending, marketplaces  
- **Real AI** — OCR, LLM analysis, Phase 2 custom fraud models  
- **Real blockchain value** — tamper-evident audit without crypto hype  
- **Achievable MVP** — not a full bank core or payments stack  

## Target customers

Banks · FinTech · Insurance · Lending · Marketplaces · Recruiting · B2B SaaS (vendor onboarding)

## Example flow (lending)

Applicant uploads passport, driver's license, business registration, tax documents → platform auto-verifies → **Risk Score: 28 (Low Risk)** → officer approves → hash anchored on **Hyperledger Fabric** → auditor retrieves proof months later.

## Core features (MVP scope)

1. Document verification  
2. Fraud detection  
3. Business risk scoring  
4. Identity validation  
5. Compliance monitoring (dashboard + alerts)  
6. Blockchain audit trail  

## User roles

| Role | Purpose |
|------|---------|
| Admin | Tenant, users, billing, integrations |
| Compliance Officer | Review queue, approve/reject, policies |
| Business User | Submit cases, upload documents |
| Auditor | Read-only proofs and history |

## Technology direction

| Layer | Choice |
|-------|--------|
| Frontend | React, Next.js, TypeScript |
| Backend | **Python (FastAPI)** *or* **C#/.NET** *or* **Go** — team selects one for MVP |
| Primary DB | PostgreSQL |
| Secondary DB | MongoDB (optional: raw OCR payloads, activity logs) |
| Cache / queue | Redis |
| AI | OpenAI / Anthropic / Gemini + LangChain; Textract OCR |
| Blockchain | Hyperledger Fabric |
| Cloud | AWS (S3, RDS, ECS/EKS, Textract) |

## Timeline

**15–16 weeks** to production-ready MVP. See [10-timeline-milestones.md](./10-timeline-milestones.md).

## Portfolio shortcut (4–6 weeks part-time)

Focus: **Upload → AI extraction → risk score → blockchain anchor**. See [11-portfolio-mvp.md](./11-portfolio-mvp.md).

## Success criteria (MVP launch)

- [ ] End-to-end case: upload → extract → validate → score → approve → chain proof  
- [ ] Multi-tenant isolation with four roles enforced  
- [ ] Compliance dashboard with real metrics  
- [ ] Professional tier fraud + reports gated correctly  
- [ ] Security review completed (no PII on-chain, encrypted S3)  

## Document map

Detailed specs: [01-platform](./01-platform-requirements.md) · [02-technical](./02-technical-requirements.md) · [03-ui-ux](./03-ui-ux-requirements.md) · [04-data-model](./04-data-model.md)