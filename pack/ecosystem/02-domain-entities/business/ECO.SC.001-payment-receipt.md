---
consumer: Payee (pilot acting as a provider), Accountant, Financial Controller
id: ECO.SC.001
layer: L7-Business
name: Funds reach the account within N banking days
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
summary: The pilot's payment reaches the payee's settlement account within the SLA
  measured in banking days. A delay triggers an incident.
type: sc
valid_from: 2026-05-31
---

# [ECO.SC.001] Funds reach the account within N banking days

## Promise

**For whom:** The payee (a pilot acting as a service provider or content author), the Accountant, and the Financial Controller.

**Why:** Make it clear where the money is between the payment gateway and the settlement account. A missed deadline is an incident to manage, not a “lost” payment.

**What they get:**
- Near-immediate payment confirmation from the gateway (a webhook with status `paid`), within minutes.
- Funds credited to the settlement account within **N banking days**. N depends on the channel and the provider agreement. It typically ranges from 1 to 7.
- A discrepancy report: If settlement takes more than N banking days, the platform automatically creates an incident with the subject “payment-settlement-overdue”.

**Invariant:** The payer's funds reach the payee's settlement account no later than N banking days after payment confirmation. If settlement takes longer, the platform creates an incident and follows the DP.SC.121 notification cascade.

**Acceptance criterion:** Over a one-month monitoring period, ≥99% of payments settle within the SLA of N banking days. The platform records every missed deadline as an incident and documents its cause before closing it.

## Main flow

```
Payer (pilot) → Payment gateway → Debit the payer's account
       │                                    │
       │                                    ▼
       │                           Webhook → platform: status "paid"
       │                                    │
       │                                    ▼
       │                           Record in finance.payments (T+0)
       │                                    │
       ▼                                    ▼
"Payment accepted" notification ← ──── Credit the payee's settlement account
                                       (T+N banking days)
                                            │
                                            ▼
                                       Compare expected and actual settlement
                                            │
                                            ├── Match → OK, close the payment
                                            └── Discrepancy → incident
```

## SLA N by channel

> Provider agreements set the exact values of N. The ranges below are typical, not binding.

| Channel (see DP.SC.112) | Typical N (banking days) | Jurisdiction |
|------------------------|--------------------------|--------------|
| YooKassa | 1-3 | Russia (sole proprietor) |
| Paybox | 1-3 | Russia (sole proprietor) |
| Stripe | 2-7 | Worldwide (Aisystant Corp USA) |
| Moneta / PayAnyWay | 3-7 | Russia, CIS, and worldwide |
| TG Stars | 21-30 (Stars to fiat via Telegram cashout) | Global |
| Manual (B2B) | Per agreement (5-30) | Depends on the legal entity |

## Failure modes

| Class | Symptom | What happens | Recovery |
|-------|---------|--------------|----------|
| **Bank reversal** | A webhook reports `paid`, then a later webhook reports `refunded` without any action by the payee | The platform records a cancellation event (ECO.D.011) and notifies the payee and the payer | Investigate the reason (chargeback or fraud) and respond through the dispute channel |
| **Currency controls** | Stripe or another international channel holds the payment for N+M days | Settlement is delayed and the status changes to `pending-verification` | Submit documents to the bank or provider. The SLA restarts when the hold is lifted |
| **Incorrect bank details** | Settlement fails and the provider still holds the funds | The platform asks the payee to confirm their bank details | Update the bank details in the provider's dashboard and retry settlement |
| **Gateway retries** | The gateway attempts the debit N times and sends duplicate webhooks | The platform uses `idempotency_key` to handle duplicates (see lessons_idempotency_hash_fallback) | Reconcile by unique transaction ID and ignore duplicates |
| **Missed SLA** | N banking days pass without settlement | The platform automatically creates a `payment-settlement-overdue` incident | Escalate to the provider and notify the payee of the expected resolution time |

## Related promises

- **Uses [ECO.D.010](ECO.D.010-payment-models.md)** — identifies the transaction model (subscription, purchase, or donation), which affects the settlement account and the fee.
- **Uses [ECO.D.012](ECO.D.012-money-vs-balances.md)** — distinguishes transactions for payment from balance tracking. ECO.SC.001 covers only transactions for payment.
- **Related to [DP.SC.112](https://github.com/aisystant/PACK-digital-platform/blob/main/pack/digital-platform/08-service-clauses/DP.SC.112-subscription-billing.md)** — covers the technical implementation of the payment channel. DP.SC.112 explains how to receive the webhook. ECO.SC.001 specifies when the funds reach the account.
- **Related to [ECO.SC.002](ECO.SC.002-refund-policy.md)** — covers refunds within X, with funds moving back through the same channel.
- **Related to [DP.SC.121](https://github.com/aisystant/PACK-digital-platform/blob/main/pack/digital-platform/08-service-clauses/DP.SC.121-ontology-grounded-answers.md)** — defines PII boundaries. The platform identifies the payer by ory_id, not by email address or phone number.

## Out of scope

- LTV, ARPU, and cohort analytics (planned for v2 in the full PACK-business).
- Tax accounting. This promise covers confirmation of settlement, not accounting entries.
- Bank statement reconciliation (a separate Service).

