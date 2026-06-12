# 10 — Timeline & Milestones (15–16 Weeks)

**Total duration:** 16 weeks (adjust to 15 by compressing week 16 buffer)  
**Team assumption:** 2–4 engineers + 1 part-time designer (weeks 1–4)  
**Greenfield:** no legacy migration

---

## Overview

| Phase | Weeks | Theme |
|-------|-------|--------|
| **A — Foundation** | 1–3 | Auth, tenants, upload, infra |
| **B — Intelligence** | 4–7 | OCR, validation, scoring |
| **C — Trust** | 8–10 | Fraud engine, Fabric audit |
| **D — Product** | 11–13 | Dashboard, reports, billing |
| **E — Launch** | 14–16 | API, hardening, production |

---

## Week-by-week plan

### Week 1 — Kickoff & scaffold

**Goals:** Repos, CI, environments, design alignment  

| Deliverable | Owner |
|-------------|-------|
| Monorepo: `web`, `api`, `worker` | Backend lead |
| Next.js shell + auth pages (mock) | Frontend |
| PostgreSQL schema v1 migrations | Backend |
| Docker Compose: PG, Redis | DevOps |
| Pick backend: FastAPI / .NET / Go (ADR) | Team |

**Milestone M1:** `main` builds in CI; login page renders.

---

### Week 2 — Authentication & RBAC

| Deliverable | |
|-------------|---|
| Register, login, refresh, logout | |
| Four roles enforced on API | |
| Organization + user invite flow | |
| Audit log for auth events | |

**Milestone M2:** Admin invites Compliance Officer; role cannot access admin routes.

---

### Week 3 — Document upload

| Deliverable | |
|-------------|---|
| S3 presigned upload | |
| Document metadata + SHA-256 | |
| Case create + status `draft` → `documents_uploaded` | |
| Upload UI wizard (step 1–2) | |

**Milestone M3:** Passport PDF stored; hash visible in API.

---

### Week 4 — OCR pipeline

| Deliverable | |
|-------------|---|
| Textract worker + Redis queue | |
| `document_extractions` persistence | |
| Mock OCR mode for local dev | |
| Case status `processing` → `validation_complete` (partial) | |

**Milestone M4:** OCR JSON returned for test passport sample.

---

### Week 5 — Identity validation

| Deliverable | |
|-------------|---|
| Rules engine: expiry, required fields | |
| Cross-document name match | |
| Validation UI on case detail | |
| `validation_results` API | |

**Milestone M5:** Mismatch case shows `needs_review`.

---

### Week 6 — Risk scoring (v1)

| Deliverable | |
|-------------|---|
| Business risk score 0–100 | |
| Factor breakdown JSON | |
| Risk gauge on case UI | |

**Milestone M6:** Sample case shows "Risk Score: 28 — Low Risk".

---

### Week 7 — Fraud detection (v1)

| Deliverable | |
|-------------|---|
| Heuristic signals + composite score | |
| Duplicate hash across org | |
| Officer review queue page | |
| LangChain risk explanation (Phase 1 AI) | |

**Milestone M7:** High fraud case auto-appears in queue.

---

### Week 8 — Case decisions & workflow

| Deliverable | |
|-------------|---|
| Approve / reject with reason codes | |
| Email notification (optional) | |
| Full case timeline tab | |
| Upload wizard complete (step 3) | |

**Milestone M8:** Officer approves case end-to-end without blockchain.

---

### Week 9 — Hyperledger Fabric (dev)

| Deliverable | |
|-------------|---|
| Fabric Docker network + chaincode | |
| `RecordVerification` invoke | |
| `blockchain_anchors` table | |

**Milestone M9:** Approved case writes tx on dev ledger.

---

### Week 10 — Blockchain productization

| Deliverable | |
|-------------|---|
| Retry job for `blockchain_pending` | |
| Auditor proof page + verify hash | |
| Fabric health in `/ready` | |

**Milestone M10:** Auditor verifies hash matches document.

---

### Week 11 — Compliance dashboard

| Deliverable | |
|-------------|---|
| KPI cards + charts (daily, risk, fraud) | |
| Role-specific dashboard | |
| `dashboard.svg` parity in UI | |

**Milestone M11:** Dashboard live with seed data.

---

### Week 12 — Reports & exports

| Deliverable | |
|-------------|---|
| CSV export | |
| PDF compliance report | |
| MongoDB for OCR raw (if adopted) | |

**Milestone M12:** Officer downloads monthly report.

---

### Week 13 — SaaS billing

| Deliverable | |
|-------------|---|
| Stripe plans: Starter, Professional | |
| Usage metering + quota enforcement | |
| Admin billing page | |

**Milestone M13:** Starter tenant blocked at 101st verification.

---

### Week 14 — Enterprise API (v1)

| Deliverable | |
|-------------|---|
| API keys + rate limits | |
| OpenAPI published | |
| Webhooks (signed) | |
| Integration test suite | |

**Milestone M14:** External script creates case via API.

---

### Week 15 — Security & performance

| Deliverable | |
|-------------|---|
| Security checklist + fixes | |
| Load test (target: 50 concurrent OCR jobs) | |
| WAF + production RDS multi-AZ | |
| Runbooks | |

**Milestone M15:** Staging sign-off checklist complete.

---

### Week 16 — Production launch (buffer)

| Deliverable | |
|-------------|---|
| Production deploy | |
| Smoke tests | |
| Handover docs | |
| Phase 2 fraud ML backlog groomed | |

**Milestone M16 — LAUNCH:** MVP live in production.

---

## Gantt (simplified)

```mermaid
gantt
  title VerifyChain 16-Week Plan
  dateFormat YYYY-MM-DD
  section Foundation
  Auth RBAC           :w2, 2026-06-08, 7d
  Document Upload     :w3, 2026-06-15, 7d
  section Intelligence
  OCR Pipeline        :w4, 2026-06-22, 7d
  Validation          :w5, 2026-06-29, 7d
  Risk Scoring        :w6, 2026-07-06, 7d
  Fraud v1            :w7, 2026-07-13, 7d
  Decisions           :w8, 2026-07-20, 7d
  section Trust
  Fabric dev          :w9, 2026-07-27, 7d
  Fabric product      :w10, 2026-08-03, 7d
  section Product
  Dashboard           :w11, 2026-08-10, 7d
  Reports             :w12, 2026-08-17, 7d
  Billing             :w13, 2026-08-24, 7d
  section Launch
  Enterprise API      :w14, 2026-08-31, 7d
  Security perf       :w15, 2026-09-07, 7d
  Production          :w16, 2026-09-14, 7d
```

*Adjust start dates to your kickoff.*

---

## Risk register

| Risk | Mitigation |
|------|------------|
| OCR accuracy low | Mock + manual review queue; sample test set week 4 |
| Fabric complexity | Dedicated week 9; use ref docs |
| Scope creep | Portfolio path in [11-portfolio-mvp.md](./11-portfolio-mvp.md) |
| Backend choice delay | ADR in week 1, max 2-day spike |

---

## Demo checkpoints (stakeholders)

| Week | Demo |
|------|------|
| 3 | Upload flow |
| 7 | Scores + fraud queue |
| 10 | Blockchain proof |
| 13 | Billing + dashboard |
| 16 | Full production walkthrough |

## Related

- [00-summary.md](./00-summary.md) · [11-portfolio-mvp.md](./11-portfolio-mvp.md)