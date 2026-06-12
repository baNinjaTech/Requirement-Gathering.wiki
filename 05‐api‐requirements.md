# 05 — API Requirements

Base path: `/api/v1`  
Auth: `Bearer` token or session cookie  
All endpoints require `organization_id` scope from auth context.

## 1. Authentication

| Method | Path | Description |
|--------|------|-------------|
| POST | `/auth/register` | Invite token required (default) |
| POST | `/auth/login` | Returns access + refresh |
| POST | `/auth/refresh` | Rotate tokens |
| POST | `/auth/logout` | Invalidate session |
| GET | `/auth/me` | Current user + role |

## 2. Users (Admin)

| Method | Path | Role |
|--------|------|------|
| GET | `/users` | Admin |
| POST | `/users/invite` | Admin |
| PATCH | `/users/{id}` | Admin |
| DELETE | `/users/{id}` | Admin |

## 3. Cases

| Method | Path | Role |
|--------|------|------|
| GET | `/cases` | All (scoped) |
| POST | `/cases` | Business User, Officer, Admin |
| GET | `/cases/{id}` | All (scoped) |
| PATCH | `/cases/{id}` | Officer, Admin |
| POST | `/cases/{id}/submit` | Business User |

## 4. Documents

| Method | Path | Role |
|--------|------|------|
| POST | `/cases/{id}/documents/presign` | Business User |
| POST | `/cases/{id}/documents` | Confirm upload + metadata |
| GET | `/cases/{id}/documents` | All (scoped) |
| GET | `/documents/{id}/download` | Presigned GET, audited |

## 5. Processing (internal/worker callbacks)

| Method | Path | Notes |
|--------|------|-------|
| POST | `/internal/ocr/callback` | Worker only, mTLS or HMAC |
| GET | `/cases/{id}/extraction` | Structured OCR result |

## 6. Decisions

| Method | Path | Role |
|--------|------|------|
| POST | `/cases/{id}/decision` | Compliance Officer, Admin |
| Body | | `{ "decision": "approved", "reason_code": "...", "note": "..." }` |

## 7. Scores & validation

| Method | Path | Role |
|--------|------|------|
| GET | `/cases/{id}/validation` | All (scoped) |
| GET | `/cases/{id}/scores` | All (scoped) |
| POST | `/cases/{id}/rescore` | Officer, Admin |

## 8. Blockchain

| Method | Path | Role |
|--------|------|------|
| GET | `/cases/{id}/blockchain-proof` | Auditor, Officer, Admin |
| POST | `/cases/{id}/blockchain/retry` | Admin (if pending) |

## 9. Dashboard

| Method | Path | Role |
|--------|------|------|
| GET | `/dashboard/metrics` | Officer, Admin, Auditor |
| GET | `/dashboard/charts/daily` | Officer, Admin |
| GET | `/reports/compliance` | Officer, Admin — query `format=csv|pdf` |

## 10. Billing (Admin)

| Method | Path | Role |
|--------|------|------|
| GET | `/billing/plan` | Admin |
| GET | `/billing/usage` | Admin |

## 11. Enterprise API keys

| Method | Path | Role |
|--------|------|------|
| POST | `/api-keys` | Admin |
| GET | `/api-keys` | Admin |
| DELETE | `/api-keys/{id}` | Admin |

Rate limit: Professional 60 req/min; Enterprise configurable.

## 12. Webhooks (Professional+)

Events: `case.submitted`, `case.processed`, `case.approved`, `case.rejected`, `fraud.alert`

Headers: `X-VerifyChain-Signature` (HMAC-SHA256)

## 13. Error format

```json
{
  "error": {
    "code": "VALIDATION_FAILED",
    "message": "Document expired",
    "details": [{ "field": "expiry_date", "issue": "past_date" }]
  }
}
```

HTTP codes: 400, 401, 403, 404, 409, 422, 429, 500.

## 14. OpenAPI deliverable

- File: `packages/contracts/openapi.yaml`  
- Updated in same PR as endpoint changes  
- CI breaks on drift (optional week 12+)  

## Related

- [02-technical-requirements.md](./02-technical-requirements.md)