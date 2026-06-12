# 02 — Technical Requirements

## 1. Architecture overview

```
┌─────────────┐     HTTPS      ┌──────────────┐
│  Next.js    │ ◄────────────► │  API Layer   │
│  (React)    │                │ Py / .NET / Go│
└─────────────┘                └──────┬───────┘
                                      │
        ┌─────────────────────────────┼─────────────────────────────┐
        ▼                             ▼                             ▼
  PostgreSQL                    MongoDB (opt)                  Redis
  (cases, users,                (OCR blobs,                     (cache,
   billing, scores)              activity logs)                  queues)
        │                             │
        └──────────────┬──────────────┘
                       ▼
              ┌────────────────┐
              │  S3 (documents) │
              └────────┬───────┘
                       │
        ┌──────────────┼──────────────┐
        ▼              ▼              ▼
   Textract      OpenAI/Claude    Hyperledger
   (OCR)         (LangChain)      Fabric Gateway
```

## 2. Backend stack (choose one for MVP)

| Option | When to choose |
|--------|----------------|
| **Python + FastAPI** | Fast iteration, strong AI ecosystem |
| **C# + .NET 8** | Enterprise team, Azure-adjacent skills |
| **Go** | High throughput workers, small binaries |

**Requirement:** Single primary API service for MVP; workers may be separate processes.

### 2.1 Shared backend requirements

- OpenAPI 3.0 spec published and versioned (`/api/v1`)  
- Multi-tenant: every query scoped by `organization_id`  
- Idempotent document upload (`Idempotency-Key` header)  
- Structured logging (JSON): `trace_id`, `org_id`, `case_id`  
- Health: `GET /health`, `GET /ready` (DB + Redis + optional Fabric)  

## 3. Frontend

- **Next.js 14+** (App Router), **React 18+**, **TypeScript** strict  
- Auth: httpOnly cookies or secure JWT storage (no localStorage for tokens)  
- API client generated from OpenAPI (optional but recommended)  
- Role-based route guards matching backend RBAC  

## 4. Data stores

### 4.1 PostgreSQL (required)

System of record for:

- Organizations, users, roles  
- Cases, documents (metadata only), extractions  
- Validation, fraud, risk assessments  
- Blockchain anchor records (`tx_id`, `block_number`)  
- Subscriptions and usage meters  

### 4.2 MongoDB (optional, recommended)

Use for:

- Large OCR JSON responses and raw provider payloads  
- Append-only **activity events** (high write volume)  
- LLM prompt/response archives (redacted) with TTL indexes  

If MongoDB omitted for MVP, store OCR JSON in PostgreSQL `JSONB` with size limits.

### 4.3 Redis

- Job queue (Bull, Celery, or native lists)  
- Rate limiting per API key / tenant  
- Session cache (if applicable)  

## 5. Document pipeline

| Stage | Technology | Notes |
|-------|------------|-------|
| Upload | S3 presigned POST | Virus scan hook before processing |
| Hash | SHA-256 | At upload complete |
| OCR | AWS Textract | Async worker |
| Structure | LangChain + LLM | Normalize to schema |
| Rules | App rules engine | Deterministic validation |
| Fraud | Heuristics + LLM | Phase 2: ML endpoint |
| Anchor | Fabric Gateway | On final decision |

## 6. AI / ML

**Phase 1 (weeks 1–10):** LLM providers — OpenAI, Anthropic, Gemini via LangChain.

Tasks: document analysis, compliance summaries, risk explanations.

**Phase 2 (weeks 11–16+):** Custom fraud model — features from metadata + activity; output `fraud_probability`.

Environment variables per tenant tier for token budgets.

## 7. Blockchain

- **Hyperledger Fabric** dev network in Docker for local  
- Chaincode: `RecordVerification`, `GetVerification`  
- Backend uses Fabric Gateway SDK  
- On failure: case status `blockchain_pending`; never fake success  

See [08-blockchain-requirements.md](./08-blockchain-requirements.md).

## 8. AWS services

| Service | Use |
|---------|-----|
| S3 | Document storage (SSE-KMS) |
| RDS | PostgreSQL |
| ECS or EKS | API + workers |
| Textract | OCR |
| Secrets Manager | Keys, DB, Fabric certs |
| CloudWatch | Logs, metrics, alarms |
| ALB | HTTPS termination |

## 9. Security requirements

- TLS 1.2+ everywhere  
- Encryption at rest: S3, RDS, MongoDB  
- No PII in application logs or on blockchain  
- OWASP ASVS Level 2 target  
- API rate limits; WAF on production ALB  
- Secrets never in git  

See [06-security-compliance.md](./06-security-compliance.md).

## 10. Observability

- Metrics: OCR duration, cases/day, fraud distribution, Fabric write latency  
- Alerts: OCR failure rate &gt; 5%, Fabric unavailable, queue depth  
- OpenTelemetry tracing (stretch, week 14+)  

## 11. Repository layout (suggested)

```
verifychain/
├── apps/web/              # Next.js
├── apps/api/              # FastAPI | dotnet | go
├── apps/worker/           # OCR + scoring jobs
├── packages/contracts/    # OpenAPI, shared types
├── chaincode/             # Fabric
├── infra/                 # Terraform/CDK
├── docs/                  # This folder
└── interfaces/            # UI mockups
```

## 12. Deployment environments

| Env | Purpose |
|-----|---------|
| `local` | Docker Compose: API, PG, Redis, Fabric, LocalStack optional |
| `staging` | Full AWS, anonymized test data |
| `production` | Multi-AZ RDS, ECS/EKS, monitored Fabric |

## 13. Definition of Done (engineering)

- Unit tests for rules and scoring  
- Integration test: upload → mock OCR → approve → mock Fabric  
- OpenAPI updated  
- No critical Sonar/security findings  
- Feature flagged per SaaS plan  

## Related

- [04-data-model.md](./04-data-model.md) · [05-api-requirements.md](./05-api-requirements.md)