# 04 — Data Model

## 1. Storage strategy

| Store | Contents |
|-------|----------|
| **PostgreSQL** | Relational core — users, cases, scores, billing, chain refs |
| **MongoDB** (optional) | Large OCR payloads, activity stream, LLM logs |
| **S3** | Binary documents (encrypted) |
| **Redis** | Queues, cache, rate limits |
| **Fabric ledger** | Hash + verification metadata only |

## 2. PostgreSQL entities

### organizations

| Column | Type | Notes |
|--------|------|-------|
| id | UUID PK | |
| name | VARCHAR | |
| plan | ENUM | starter, professional, enterprise |
| created_at | TIMESTAMPTZ | |

### users

| Column | Type | Notes |
|--------|------|-------|
| id | UUID PK | |
| organization_id | UUID FK | |
| email | VARCHAR UNIQUE | per org |
| password_hash | VARCHAR | |
| role | ENUM | admin, compliance_officer, business_user, auditor |
| status | ENUM | active, invited, disabled |

### cases

| Column | Type | Notes |
|--------|------|-------|
| id | UUID PK | |
| organization_id | UUID FK | |
| type | ENUM | individual, business, both |
| status | ENUM | see lifecycle doc |
| applicant_display_name | VARCHAR | |
| created_by | UUID FK → users | |
| assigned_officer_id | UUID FK nullable | |
| created_at, updated_at | TIMESTAMPTZ | |

### documents

| Column | Type | Notes |
|--------|------|-------|
| id | UUID PK | |
| case_id | UUID FK | |
| document_type | ENUM | passport, drivers_license, … |
| s3_key | VARCHAR | |
| sha256_hash | CHAR(64) | |
| mime_type | VARCHAR | |
| size_bytes | BIGINT | |
| upload_status | ENUM | uploading, complete, failed |
| uploaded_by | UUID FK | |

### document_extractions

| Column | Type | Notes |
|--------|------|-------|
| id | UUID PK | |
| document_id | UUID FK | |
| provider | VARCHAR | textract, … |
| extracted_json | JSONB | structured fields |
| confidence_json | JSONB | per-field scores |
| status | ENUM | pending, completed, failed |
| processed_at | TIMESTAMPTZ | |

### validation_results

| Column | Type | Notes |
|--------|------|-------|
| id | UUID PK | |
| case_id | UUID FK | |
| status | ENUM | passed, failed, needs_review |
| issues | JSONB | array of {code, message, severity} |
| evaluated_at | TIMESTAMPTZ | |

### fraud_assessments

| Column | Type | Notes |
|--------|------|-------|
| id | UUID PK | |
| case_id | UUID FK | |
| score | SMALLINT | 0–100 |
| level | ENUM | low, medium, high |
| signals | JSONB | |
| explanation | TEXT | |
| model_version | VARCHAR | heuristic-v1, ml-v1, … |
| created_at | TIMESTAMPTZ | |

### risk_assessments

| Column | Type | Notes |
|--------|------|-------|
| id | UUID PK | |
| case_id | UUID FK | |
| score | SMALLINT | 0–100 |
| level | ENUM | low, medium, high |
| factors | JSONB | weighted breakdown |
| created_at | TIMESTAMPTZ | |

### case_decisions

| Column | Type | Notes |
|--------|------|-------|
| id | UUID PK | |
| case_id | UUID FK | |
| decision | ENUM | approved, rejected |
| reason_code | VARCHAR | |
| note | TEXT | |
| decided_by | UUID FK | |
| decided_at | TIMESTAMPTZ | |

### blockchain_anchors

| Column | Type | Notes |
|--------|------|-------|
| id | UUID PK | |
| case_id | UUID FK | |
| document_hash | CHAR(64) | |
| verification_result | VARCHAR | |
| verifier_id | UUID | |
| fabric_tx_id | VARCHAR | |
| block_number | BIGINT | |
| channel_id | VARCHAR | |
| anchored_at | TIMESTAMPTZ | |

### usage_events

| Column | Type | Notes |
|--------|------|-------|
| id | UUID PK | |
| organization_id | UUID FK | |
| case_id | UUID FK | |
| event_type | ENUM | verification_completed |
| recorded_at | TIMESTAMPTZ | |

### audit_events (append-only)

| Column | Type | Notes |
|--------|------|-------|
| id | BIGSERIAL PK | |
| organization_id | UUID | |
| actor_id | UUID | |
| action | VARCHAR | |
| resource_type | VARCHAR | |
| resource_id | UUID | |
| payload | JSONB | |
| ip_address | INET | |
| created_at | TIMESTAMPTZ | |

## 3. MongoDB collections (optional)

### ocr_raw_responses

```json
{
  "_id": "ObjectId",
  "document_id": "uuid",
  "provider": "textract",
  "raw": { },
  "created_at": "ISODate"
}
```

### activity_events

High-volume user actions for fraud features (Phase 2).

**TTL:** 90 days default unless Enterprise retention.

## 4. Indexes (PostgreSQL)

- `cases(organization_id, status, created_at DESC)`  
- `documents(sha256_hash)` — fraud duplicate detection  
- `documents(case_id)`  
- `blockchain_anchors(case_id)`  
- `usage_events(organization_id, recorded_at)`  

## 5. ER diagram (logical)

```mermaid
erDiagram
  organizations ||--o{ users : has
  organizations ||--o{ cases : owns
  cases ||--o{ documents : contains
  documents ||--o| document_extractions : has
  cases ||--o{ validation_results : has
  cases ||--o{ fraud_assessments : has
  cases ||--o{ risk_assessments : has
  cases ||--o| case_decisions : has
  cases ||--o{ blockchain_anchors : has
```

## 6. Data retention

| Data | Starter | Professional | Enterprise |
|------|---------|----------------|------------|
| Cases + docs | 90 days | 12 months | Contract |
| Audit logs | 90 days | 12 months | 7 years option |
| Mongo OCR raw | 30 days | 90 days | Contract |

## Related

- [05-api-requirements.md](./05-api-requirements.md)  
- [02-technical-requirements.md](./02-technical-requirements.md)