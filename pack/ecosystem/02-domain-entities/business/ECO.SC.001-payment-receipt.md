---
consumer: Payment recipient (pilot acting as provider), Accountant, Financial Controller
id: ECO.SC.001
layer: L7-Business
name: Funds reach the recipient's bank account within N banking days
related:
  extends: []
  realizes: []
  see_also:
  - DP.SC.112
  - DP.SC.121 (PII boundaries)
  - ECO.SC.002
  uses:
  - ECO.D.010
  - ECO.D.012
s2r_families:
- F7
status: draft
summary: The pilot's payment reaches the recipient's bank account within the SLA,
  measured in banking days. If settlement exceeds the SLA, the platform opens an incident.
type: sc
valid_from: 2026-05-31
---

# [ECO.SC.001] Funds reach the recipient's bank account within N banking days

## Promise

**For whom:** The payment recipient (a pilot acting as a service provider or content author), the Accountant, and the Financial Controller.

**Why:** Make it clear where the money is between the payment gateway and the recipient's bank account. A late settlement is an incident to resolve, not a "lost" payment.

**What they get:**
- Payment confirmation from the gateway (webhook, status `paid`) within minutes.
- Funds credited to the recipient's bank account within **N banking days**. N depends on the channel, and the provider agreement specifies it. Typical values range from 1 to 7.
- A discrepancy report: if settlement takes more than N banking days, the platform automatically opens an incident with the subject `payment-settlement-overdue`.

**Invariant:** The payer's funds reach the recipient's bank account no later than N banking days after payment confirmation. If settlement exceeds N, the platform opens an incident and follows the DP.SC.121 notification cascade.

**Acceptance criterion:** Over a one-month monitoring period, ≥99% of payments settle within the SLA of N banking days. The platform records each breach as an incident and closes it with the cause documented.

## Main flow

```text
Payer (pilot) → Payment gateway → Debit the payer's account
       │                                      │
       │                                      ▼
       │                             Webhook → platform: status "paid"
       │                                      │
       │                                      ▼
       │                             Record in finance.payments (T+0)
       │                                      │
       ▼                                      ▼
"Payment accepted" notification ← ──── Credit the recipient's bank account
                                      (T+N banking days)
                                               │
                                               ▼
                                      Reconcile: expected vs. actual
                                               │
                                               ├── Match → OK, close the payment
                                               └── Discrepancy → open an incident
```

## SLA N by channel

> Provider agreements specify the exact values of N. The values below are typical, not binding.

| Channel (see DP.SC.112) | Typical N (banking days) | Jurisdiction |
|------------------------|--------------------------|--------------|
| YooKassa | 1-3 | Russia (sole proprietor) |
| Paybox | 1-3 | Russia (sole proprietor) |
| Stripe | 2-7 | Worldwide (Aisystant Corp USA) |
| Moneta / PayAnyWay | 3-7 | Russia, CIS, and worldwide |
| TG Stars | 21-30 (Stars → fiat via Telegram cashout) | Global |
| Manual (B2B) | As specified in the agreement (5-30) | Depends on the legal entity |

## Failure modes

| Class | Symptom | What happens | Recovery |
|-------|---------|--------------|----------|
| **Bank reverses the transaction** | A `paid` webhook is followed by `refunded` without any action by the recipient | The platform records a cancellation event (ECO.D.011) and notifies the recipient and payer | Investigate the cause (chargeback, fraud) and respond through the dispute channel |
| **Foreign exchange controls** | Stripe or another international channel holds the payment for N+M days | Settlement is delayed, and the payment status becomes `pending-verification` | Submit the documents to the bank or provider. Reset the SLA once the hold is lifted |
| **Incorrect bank details** | Settlement fails, and the provider still holds the funds | The platform asks the recipient to confirm their bank details | Update the bank details in the provider dashboard and retry settlement |
| **Gateway retries** | The gateway makes N debit attempts, producing duplicate webhooks | The platform uses `idempotency_key` to process events idempotently (see lessons_idempotency_hash_fallback) | Reconcile by unique transaction ID and ignore duplicates |
| **SLA breach** | N banking days pass without settlement | The platform automatically opens a `payment-settlement-overdue` incident | Escalate to the provider and notify the recipient of the expected resolution time |

## Relationship to other promises

- **Uses [ECO.D.010](ECO.D.010-payment-models.md)** — identifies the transaction model (subscription, purchase, or donation). The model determines which bank account and fee apply.
- **Uses [ECO.D.012](ECO.D.012-money-vs-balances.md)** — distinguishes transactions that involve payment from balance tracking. ECO.SC.001 covers only transactions that involve payment.
- **Related to [DP.SC.112](https://github.com/aisystant/PACK-digital-platform/blob/main/pack/digital-platform/08-service-clauses/DP.SC.112-subscription-billing.md)** — implements the payment channel. DP.SC.112 covers how to receive the webhook. ECO.SC.001 covers when the funds reach the bank account.
- **Related to [ECO.SC.002](ECO.SC.002-refund-policy.md)** — Refund within X (full or partial). Funds move in the opposite direction through the same channel.
- **Related to [DP.SC.121](https://github.com/aisystant/PACK-digital-platform/blob/main/pack/digital-platform/08-service-clauses/DP.SC.121-ontology-grounded-answers.md)** — defines PII boundaries. The platform identifies the payer by `ory_id`, not by email address or phone number.

## Out of scope

- LTV, ARPU, and cohort analytics (planned for v2).
- Tax accounting. This promise covers settlement only, not journal entries.
- Reconciliation against bank statements (a separate service).

