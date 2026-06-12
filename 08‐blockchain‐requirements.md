# 08 — Blockchain Requirements

## 1. Decision

| Option | MVP |
|--------|-----|
| **Hyperledger Fabric** | **Selected** — enterprise private ledger |
| Polygon | Future optional public anchor — not MVP |

## 2. Rationale (Fabric)

- Private, permissioned network  
- Enterprise procurement friendly  
- No cryptocurrency required  
- Channel-based confidentiality  
- Pluggable endorsement policies  

## 3. On-chain data

```json
{
  "documentHash": "sha256-hex",
  "caseId": "uuid",
  "tenantId": "org-uuid",
  "verificationResult": "approved",
  "verifierId": "user-uuid",
  "timestamp": "2026-06-04T12:00:00Z"
}
```

**Never store:** files, names, addresses, OCR text.

## 4. Chaincode functions

| Function | Description |
|----------|-------------|
| `RecordVerification` | Append verification event |
| `GetVerification` | Query by hash or caseId |
| `GetHistory` | Optional append-only history |

## 5. Integration

- Backend: Fabric Gateway SDK (match backend language)  
- Trigger: on `approved` or `rejected` final decision  
- Persist: `fabric_tx_id`, `block_number`, `channel_id` in PostgreSQL  
- Failure: status `blockchain_pending`; retry job; alert ops  

## 6. Development environment

- Docker Compose: 1 orderer, 2 peers, 1 CA  
- Scripts: channel create, deploy chaincode, smoke test  
- Document in `ref/hyperledger-fabric-quick-reference.pdf`

## 7. Auditor verification flow

1. Download document from S3 (authorized)  
2. Recompute SHA-256  
3. Compare to on-chain hash via API  
4. Display match ✓ / mismatch ✗  

## 8. Acceptance criteria

- [ ] Local Fabric network documented  
- [ ] Approval writes tx within 30s (p95, dev)  
- [ ] Auditor UI shows tx + verify result  
- [ ] No regression if Fabric down (queue, don't lose decision)  

## Related

- [02-technical-requirements.md](./02-technical-requirements.md)