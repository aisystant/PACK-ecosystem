---
consumer: Payer (pilot), Sales Manager, Accountant, Financial Controller
id: ECO.SC.002
layer: L7-Business
name: Refund within X (full or partial)
related:
  extends: []
  realizes: []
  see_also:
  - DP.SC.112
  - ECO.SC.001
  uses:
  - ECO.D.010
  - ECO.D.011
  - ECO.D.012
s2r_families:
- F7
status: draft
summary: The payer receives a full or partial refund within a defined window X after
  payment. The main flow and failure modes cover common scenarios.
type: sc
valid_from: 2026-05-31
---

# [ECO.SC.002] Refund within X (full or partial)

## Promise

**Who:** The Payer (pilot or corporate customer), the Sales Manager (processes manual refunds), the Accountant (records refunds), and the Financial Controller.

**Why:** A clear refund rule defines when payers can get their money back within a set window X. It protects payers from losing money on a service they do not receive while limiting abuse.

**What they get:**
- The option to request a **full refund** within window X₁ (typically 14 days after payment, or a 7-day grace period for subscriptions).
- The option to request a **partial refund** within a longer window X₂ > X₁ if additional conditions apply. For example, the payer can request a refund for the unused months of a subscription.
- A clear way to submit a request (`/cancel` in the bot, a form in the account dashboard, or the Sales Manager for B2B requests).
- A notification about the status of the request within N banking days.

**Invariant:** The following rules determine whether a refund is available:
- **Subscription (ECO.D.010):** The payer can get a full refund during the grace period (for example, within 7 days of the charge). After that, the policy determines whether to refund unused billing cycles on a pro rata basis or decline the request.
- **Purchase (ECO.D.010):** The payer can get a full refund within X₁ if they have not used the product. Otherwise, the request is declined or a partial refund applies.
- **Donation (ECO.D.010):** The recipient may issue a refund but has no obligation to do so.

The refund policy and terms of sale set the exact values for X₁ and X₂. This service promise defines only how the windows work.

**Acceptance criterion:** The request is processed within N banking days. The decision (approve / partial / decline) and its reason are recorded. The payer receives the refund through the original payment channel.

## Main flow

```
Payer → Refund request (bot /cancel, form, or contact Sales)
       │
       ▼
Check window X₁ / X₂ ─────► Window expired ─► Decline with explanation
       │
       ▼
Check reason (optional) ───► Unacceptable reason ─► Decline
       │
       ▼
Calculate amount:
   - full refund (within X₁) → 100% of the payment
   - partial refund (within X₂) → prorate according to the rule
       │
       ▼
Process through payment channel ─► Debit recipient ─► Credit payer
       │                                              (T+N banking days)
       ▼
Update status:
   - ECO.D.011: cancellation event (for subscriptions)
   - finance.payments: status "refunded" / "partial-refund"
   - ECO.D.012: handle bonus points according to balance rules, without converting them to fiat currency
       │
       ▼
Notify payer: "Refund of RUB N to payment channel Y. Expected arrival: T+M days."
```

## Failure modes

| Class | Symptom | What happens | Recovery |
|-------|---------|---------------|----------|
| **Expired refund window** | The request arrives after X₁ (or X₂ for a partial refund) | The system automatically declines the request and gives the date the window closed | Escalate to the Sales Manager for exceptions under the B2B contract |
| **Wrong payment channel** | The payer paid through channel A but requests a refund through channel B | The system declines the request because payment systems require refunds through the original channel | Notify the payer and ask them to resubmit the request for the original channel |
| **Partial refund with bonus points** | The payer used both bonus points (ECO.D.012) and money | The system refunds the monetary portion through the payment channel and handles bonus points under the balance rules without converting them to money | Process the two streams separately and send one notification with a breakdown |
| **Refund after a chargeback** | The payer initiates a chargeback with their bank and also requests a refund | The chargeback takes priority because the bank has already withdrawn the funds. Do not issue a second refund | Coordinate with the bank. If both transactions go through, recover the duplicate amount from the payer |
| **Refund after revenue sharing settlement** | The author or instructor has already received their share of the payment | Deduct the amount from the Stakeholder's next payout (see DP.SC.112 for chargeback rules) | Notify the Stakeholders and record the adjustment in the ledger |
| **Payment channel does not support refunds** | Telegram only allows cashback in the form of new Stars | The payer receives new Stars rather than fiat currency | Notify the payer in advance and offer Platform points as an alternative |

## Related promises

- **Uses [ECO.D.010](ECO.D.010-payment-models.md)** — refund rules differ for subscriptions, purchases, and donations.
- **Uses [ECO.D.011](ECO.D.011-retention-vs-cancel.md)** — a subscription refund generates a cancellation event.
- **Uses [ECO.D.012](ECO.D.012-money-vs-balances.md)** — monetary refunds and bonus point returns follow separate flows.
- **Related to [ECO.SC.001](ECO.SC.001-payment-receipt.md)** — the refund uses the original payment channel and the same banking-day SLA (T+N).
- **Related to [DP.SC.112](https://github.com/aisystant/PACK-digital-platform/blob/main/pack/digital-platform/08-service-clauses/DP.SC.112-subscription-billing.md)** — covers cancellation and Stars refunds in the bot, as well as chargebacks against revenue sharing payouts.

## Out of scope

- Exact values for X₁ and X₂. The business sets them in the terms of sale, not in the Pack.
- Lifetime value (LTV) calculations that account for refund rates. These belong in v2.
- Tax treatment of refunds, including VAT refunds and tax return adjustments. A separate Service handles these.

