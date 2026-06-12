# 03 — UI/UX Requirements

## 1. Design principles

| Principle | Application |
|-----------|-------------|
| **Trust first** | Calm palette, clear security cues, no dark patterns |
| **Clarity under load** | Compliance officers review dozens of cases — scannable tables |
| **Progressive disclosure** | Business Users see simple flows; power features for officers |
| **Accessible** | WCAG 2.1 AA target; keyboard nav on review queue |
| **Honest AI** | Show confidence scores and "why" for fraud/risk |

## 2. Visual direction

- **Primary:** Deep blue `#1a365d` (trust, finance)  
- **Accent:** Teal `#319795` (verified / success)  
- **Warning:** Amber `#d69e2e` (needs review)  
- **Danger:** Red `#e53e3e` (high fraud / rejected)  
- **Neutrals:** Gray scale for data-heavy tables  
- **Typography:** Inter or system UI stack  
- **Density:** Comfortable default; compact mode for officer queue (optional)  

## 3. Information architecture

```
/login
/dashboard                    ← role-specific home
/cases
  /cases/new                  ← Business User wizard
  /cases/[id]                 ← detail + documents + scores
  /cases/[id]/review          ← Compliance Officer
/cases/queue                  ← officer pending list
/compliance                   ← charts + exports
/audit                        ← Auditor proofs list
/settings                     ← Admin: users, billing, API keys
/help
```

## 4. Key screens (see interfaces/)

| Screen | File | Primary user |
|--------|------|--------------|
| Compliance dashboard | `dashboard.svg` | Officer, Admin |
| Case detail | `case-detail.svg` | All roles |
| Document upload wizard | `upload-wizard.svg` | Business User |
| Review queue | `review-queue.svg` | Compliance Officer |
| Blockchain proof | `blockchain-proof.svg` | Auditor |

## 5. Screen requirements

### 5.1 Dashboard

- KPI cards: verifications today, pending review, fraud alerts, approval rate  
- Charts: daily volume (14d), risk distribution donut, fraud trend line  
- Quick actions: "New case", "Review queue" (role-gated)  
- Empty state with onboarding checklist for new tenants  

### 5.2 Case detail

**Header:** Case ID, status badge, risk pill, fraud pill, assigned officer  
**Tabs:** Documents | Validation | Scores | Timeline | Blockchain  
**Documents tab:** Thumbnail, type, OCR preview, confidence, re-upload  
**Scores tab:** Risk breakdown bars, fraud signals list, LLM explanation (collapsible)  
**Blockchain tab:** Hash, tx ID, verify button, copy proof JSON  

### 5.3 Upload wizard (3 steps)

1. Select case type: Individual / Business / Both  
2. Upload files (drag-drop) with per-slot document type  
3. Review checklist → Submit for processing  

Progress indicator; clear error per file.

### 5.4 Review queue

- Sortable table: case ID, applicant name, risk, fraud, submitted, SLA timer  
- Bulk assign (stretch)  
- Row click → case detail in review mode with Approve / Reject / Request info  
- Reject requires reason code + optional note  

### 5.5 Auditor view

- Read-only case detail  
- Export proof package (PDF): hash, tx, timestamp, verifier  
- No edit controls visible  

## 6. Component library

Use **shadcn/ui** or **MUI** — pick one in week 1 spike; document in ADR.

**Required components:**

- Data table with pagination and filters  
- Status badges (`draft`, `processing`, `approved`, …)  
- Risk gauge (0–100)  
- File upload dropzone  
- Toast notifications for async OCR complete  
- Modal for reject reason  

## 7. Responsive behavior

| Breakpoint | Behavior |
|------------|----------|
| Desktop (≥1280px) | Full dashboard + side nav |
| Tablet | Collapsible nav; tables horizontal scroll |
| Mobile | Business User upload only priority; officer review desktop-first |

## 8. UX copy tone

- Professional, concise  
- Example button: "Submit for verification" not "Go"  
- Fraud alert: "High fraud risk (82%) — review recommended"  

## 9. Loading and errors

- Skeleton loaders on dashboard and case detail  
- OCR processing: progress bar + "Usually under 2 minutes"  
- Failed OCR: retry button + support link  
- 403: explain missing role, link to Admin  

## 10. Deliverables from design

- [ ] Figma file (or equivalent) aligned with SVG mockups in `/interfaces`  
- [ ] Icon set for document types  
- [ ] Empty/error state illustrations (optional)  

## Related

- [../interfaces/README.md](../interfaces/README.md)  
- [01-platform-requirements.md](./01-platform-requirements.md)