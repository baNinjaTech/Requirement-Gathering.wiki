# 07 — AI & ML Requirements

## Phase 1 — LLM APIs (Weeks 3–12)

### Providers

- OpenAI  
- Anthropic  
- Google Gemini  

**Abstraction:** single interface; config-driven provider per environment.

### Use cases

| Task | Input | Output |
|------|-------|--------|
| Document analysis | OCR text + doc type | Anomalies, missing info flags |
| Compliance summary | Case JSON | Narrative for officer |
| Risk explanation | Scores + signals | Plain-language audit text |

### Orchestration

- **LangChain** (or equivalent) for prompts, parsers, retries  
- Prompts versioned in repo: `prompts/v1/`  
- Structured JSON output via schema validation  

### OCR (not LLM)

- **AWS Textract** primary  
- Pluggable: Google Document AI, Azure Document Intelligence  

## Phase 2 — Custom fraud model (Weeks 13–16+)

### Input features

- Document metadata (type, country, confidence)  
- User activity (velocity, IP country hash)  
- Business info (industry, age)  
- Graph: duplicate `sha256` across org-global index (privacy-reviewed)  

### Output

```json
{
  "fraud_probability": 0.82,
  "model_version": "fraud-v1.0.0"
}
```

### Training data

- Labels from Compliance Officer decisions  
- Minimum 500 labeled cases before first training (guideline)  

## MVP fraud (heuristics — Weeks 6–8)

| Signal | Weight (example) |
|--------|------------------|
| DUPLICATE_DOCUMENT_HASH | 40 |
| PDF_EDIT_METADATA | 25 |
| HIGH_RISK_COUNTRY | 20 |
| ADDRESS_MISMATCH | 15 |

Combine to 0–100 `fraud_risk_score`.

## Quality & safety

- Log token usage per tenant  
- Max tokens per request by plan  
- No customer PII in third-party training (contractual)  
- Human-in-the-loop for high fraud  

## Acceptance criteria

- [ ] OCR extracts required fields with &gt;85% success on clean scans (test set)  
- [ ] LLM explanation generated for 100% of scored cases  
- [ ] Fraud score reproducible given same inputs (deterministic heuristics)  

## Related

- [ref/](../ref/) — OCR and fraud reference PDFs