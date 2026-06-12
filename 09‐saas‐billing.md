# 09 — SaaS & Billing Requirements

## Plans

| Plan | Verifications/mo | Features |
|------|------------------|----------|
| **Starter** | 100 | Basic AI, dashboard, 90-day retention |
| **Professional** | 1,000 | Fraud detection, reports, blockchain, webhooks |
| **Enterprise** | Unlimited* | API, custom workflows, SSO, SLA |

## Metering

- Count **1 verification** when case reaches `approved` or `rejected`  
- Store in `usage_events`; aggregate daily  
- Block or warn at 100% quota (configurable)  

## Payment integration

- **Stripe** subscriptions + metered usage (recommended)  
- Admin portal: plan, usage, invoices (Stripe Customer Portal)  

## Entitlements (feature flags)

```
starter:     ocr, validation, basic_risk
professional: + fraud, reports, blockchain, webhooks
enterprise:  + api, sso, custom_rules
```

Middleware checks plan before endpoint execution.

## Week 12–14 implementation

See [10-timeline-milestones.md](./10-timeline-milestones.md).