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

**Who it is for:** The Payer (a pilot or corporate customer), the Sales Manager (who processes manual refunds), the Accountant (who records refunds), and the Financial Controller.

**Why:** A clear refund policy defines a time window X. It protects payers from losing money on a service they do not receive and limits abuse.

**What the payer gets:**
- The option to request a **full refund** within window X₁ (typically 14 days from payment, or a 7-day grace period for subscriptions).
- The option to request a **partial refund** within window X₂ > X₁ if additional conditions apply (for example, for the remaining unused months of a subscription).
- A clear way to request a refund (`/cancel` in the bot, a form in the account portal, or the Sales Manager for B2B).
- An update on the request status within N banking days.

**Invariant:** The following rules govern refunds:
- **Subscription (ECO.D.010):** The payer can get a full refund during the grace period (for example, within 7 days of the charge). After that, the policy determines whether the payer gets a pro rata refund for unused billing cycles or no refund.
- **Purchase (ECO.D.010):** The payer can get a full refund within X₁ if they have not used the product. Otherwise, the request is declined or the payer gets a partial refund.
- **Donation (ECO.D.010):** The recipient can choose to issue a refund but has no obligation to do so.

The refund policy and terms of offer specify the values for X₁ and X₂. This document defines only the structure of the Service Promise, not the values.

**Acceptance criterion:** The request is processed within N banking days. The decision (approve / partial / decline) is recorded with a reason. The refund goes back to the payer through the original payment channel.

## Main flow

```
Payer → Refund request (bot /cancel, form, or contact Sales)
       │
       ▼
Check window X₁ / X₂ ─────► Window expired ─► Decline with an explanation
       │
       ▼
Check reason (optional) ─────► Unacceptable reason ─► Decline
       │
       ▼
Calculate amount:
   - full refund (within X₁)    → 100% of the payment
   - partial refund (within X₂) → pro rata under the policy
       │
       ▼
Process through payment channel ─► Debit recipient ─► Credit payer
       │                                               (T+N banking days)
       ▼
Update status:
   - ECO.D.011: cancel event (for subscriptions)
   - finance.payments: status "refunded" / "partial-refund"
   - ECO.D.012: handle bonuses under balance rules, without converting them to fiat
       │
       ▼
Notify payer: "Refund of N rubles to channel Y. Expected credit: T+M days."
```

## Failure modes

| Class | Symptom | What happens | Recovery |
|-------|---------|---------------|----------|
| **Expired window** | The request arrives after X₁ (or X₂ for a partial refund) | The system automatically declines the request and gives the date the window closed | Escalate to the Sales Manager for any exceptions under the B2B contract |
| **Wrong channel** | The payer uses channel A to pay but requests a refund through channel B | The system declines the request. Payment systems require refunds through the original channel | Notify the payer and submit a new request for the original channel |
| **Partial refund with bonuses** | The payer uses both bonuses (ECO.D.012) and money | Return the monetary portion through the payment channel. Restore bonuses under the balance rules without converting them to money | Process the two flows separately and send one notification with a breakdown |
| **Refund after chargeback** | The payer initiates a chargeback with the bank and requests a refund at the same time | Do not refund the payment twice. Give the chargeback priority because the bank has already withdrawn the funds | Coordinate with the bank. If both transactions go through, recover the duplicate amount from the payer |
| **Refund after revenue sharing settlement** | The payment has already been distributed (the author or instructor has received a share) | Deduct the amount from the Stakeholder's next payout (see DP.SC.112 for chargeback handling) | Notify the affected Stakeholders and record the adjustment in the ledger |
| **Channel does not support refunds** | Telegram limits TG Stars cashback to newly issued Stars | Return the amount as new Stars, not as fiat currency | Notify the payer in advance. Offer Platform points as an alternative |

## Related promises

- **Uses [ECO.D.010](ECO.D.010-payment-models.md)** — refund rules differ for subscriptions, purchases, and donations.
- **Uses [ECO.D.011](ECO.D.011-retention-vs-cancel.md)** — a subscription refund generates a cancel event.
- **Uses [ECO.D.012](ECO.D.012-money-vs-balances.md)** — refunding money and restoring bonuses follow separate flows.
- **Related to [ECO.SC.001](ECO.SC.001-payment-receipt.md)** — the refund uses the original payment channel and the same SLA in banking days (T+N).
- **Related to [DP.SC.112](https://github.com/aisystant/PACK-digital-platform/blob/main/pack/digital-platform/08-service-clauses/DP.SC.112-subscription-billing.md)** — covers subscription cancellation and Stars refunds in the bot, as well as chargeback recovery from revenue sharing payouts.

## Out of scope

- Exact values for X₁ and X₂. The terms of offer specify these business policy values, not the Pack.
- LTV calculation that accounts for the refund rate (v2).
- Tax treatment of refunds. VAT refunds and adjustments to tax returns belong to a separate Service.

