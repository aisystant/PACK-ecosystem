---
consumer: Payment recipient (pilot acting as a provider), accountant, financial controller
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
summary: The pilot's payment reaches the recipient's bank account within the SLA measured
  in banking days. Any delay beyond the deadline triggers an incident.
type: sc
valid_from: 2026-05-31
---

# [ECO.SC.001] Funds reach the recipient's bank account within N banking days

## Promise

**For:** The payment recipient (a pilot acting as a service provider or content author), the accountant, and the financial controller.

**Why:** Make it clear where the money is between the payment gateway and the recipient's bank account. If a payment misses the deadline, treat it as an incident to resolve, not as a lost payment.

**What they receive:**
- Payment confirmation from the gateway (webhook, status `paid`) within minutes.
- Funds credited to the recipient's bank account within **N banking days**. N depends on the channel. The provider agreement sets the deadline, typically 1–7 banking days.
- An automatic incident report titled `payment-settlement-overdue` if the funds do not arrive within N banking days.

**Invariant:** The payer's funds reach the recipient's bank account no later than N banking days after payment confirmation. Any delay beyond that deadline triggers an incident and follows the DP.SC.121 notification cascade.

**Acceptance criterion:** Over a one-month monitoring period, ≥99% of payments reach the recipient's account within the SLA of N banking days. Every missed deadline is recorded as an incident and closed with the cause documented.

## Main flow

```
Payer (pilot) → Payment gateway → Debit the payer's account
       │                                     │
       │                                     ▼
       │                           Webhook → Platform: status "paid"
       │                                     │
       │                                     ▼
       │                           Record in finance.payments (T+0)
       │                                     │
       ▼                                     ▼
"Payment accepted" notification ← ──── Credit the recipient's bank account
                                        (T+N banking days)
                                                │
                                                ▼
                                       Compare expected and actual settlement
                                                │
                                                ├── Match → OK, close the payment
                                                └── Discrepancy → Incident
```

## SLA by channel

> Provider agreements set the exact value of N. The figures below are typical ranges, not requirements.

| Channel (see DP.SC.112) | Typical N (banking days) | Jurisdiction |
|-------------------------|--------------------------|--------------|
| YooKassa | 1–3 | Russia (sole proprietor) |
| Paybox | 1–3 | Russia (sole proprietor) |
| Stripe | 2–7 | Worldwide (Aisystant Corp USA) |
| Moneta / PayAnyWay | 3–7 | Russia, CIS, and worldwide |
| TG Stars | 21–30 (convert Stars to fiat through Telegram cashout) | Worldwide |
| Manual (B2B) | Per agreement (5–30) | Depends on the legal entity |

## Failure modes

| Class | Symptom | What happens | Recovery |
|-------|---------|--------------|----------|
| **Bank reverses the transaction** | A `paid` webhook is followed by `refunded` without any action by the recipient | The Platform records a cancellation event (ECO.D.011) and notifies the recipient and payer | Determine the cause (such as a chargeback or fraud) and reply through the dispute channel |
| **Foreign exchange controls** | Stripe or another international channel holds the payment for N+M days | Settlement is delayed and the status changes to `pending-verification` | Submit documents to the bank or provider. Restart the SLA clock when the hold is lifted |
| **Incorrect bank details** | Settlement fails and the provider still holds the funds | The Platform asks the recipient to confirm their bank details | Update the details in the provider portal and retry settlement |
| **Gateway retry logic** | The gateway attempts the debit N times and sends duplicate webhooks | The Platform uses `idempotency_key` to ensure idempotency (see lessons_idempotency_hash_fallback) | Reconcile by unique transaction ID and ignore duplicates |
| **Settlement exceeds N banking days** | N banking days pass and the funds have not arrived | The Platform automatically opens a `payment-settlement-overdue` incident | Escalate to the provider and notify the recipient at the same time. Include the expected resolution date and time |

## Related promises

- **Uses [ECO.D.010](ECO.D.010-payment-models.md)** — Defines the transaction model (subscription, purchase, or donation), which determines the bank account and fee.
- **Uses [ECO.D.012](ECO.D.012-money-vs-balances.md)** — Distinguishes transactions that move money from balance tracking. ECO.SC.001 covers only transactions that move money.
- **Related to [DP.SC.112](https://github.com/aisystant/PACK-digital-platform/blob/main/pack/digital-platform/08-service-clauses/DP.SC.112-subscription-billing.md)** — Covers how the payment channel receives a webhook. ECO.SC.001 covers when the funds actually reach the account.
- **Related to [ECO.SC.002](ECO.SC.002-refund-policy.md)** — Refund within X (full or partial). Funds move back through the same channel.
- **Related to [DP.SC.121](https://github.com/aisystant/PACK-digital-platform/blob/main/pack/digital-platform/08-service-clauses/DP.SC.121-ontology-grounded-answers.md)** — Defines the boundaries for personally identifiable information. The Platform identifies the payer by `ory_id`, not by email address or phone number.

## Out of scope

- LTV, ARPU, and cohort analytics (planned for v2 in the full PACK-business).
- Tax accounting. The promise covers only receipt of funds, not accounting entries.
- Reconciliation against bank statements. A separate service handles it.

