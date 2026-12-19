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
summary: The payer receives a full or partial refund within a specified window X after
  payment. The flow and failure modes cover common scenarios.
type: sc
valid_from: 2026-05-31
---

# [ECO.SC.002] Refund within X (full or partial)

## Promise

**Who it serves:** The Payer (pilot or corporate customer), the Sales Manager (who processes manual refunds), the Accountant (who records refunds), and the Financial Controller.

**Why:** A clear refund rule sets a fixed window X. It protects the Payer from losing money on a service they do not receive while limiting abuse.

**What they get:**
- A way to request a **full refund** within window X₁ (typically 14 days from payment, or a 7-day grace period for subscriptions).
- A way to request a **partial refund** within window X₂ > X₁ if additional conditions apply (for example, a refund for the remaining unused months of a subscription).
- A clear way to submit a request (`/cancel` in the bot, a form in the user account, or the Sales Manager for B2B).
- A notification about the request status within N banking days.

**Invariant:** The refund rules are:
- **Subscription (ECO.D.010):** Issue a full refund within the grace period (for example, 7 days after the charge). After that, issue a pro rata refund for unused billing cycles or decline the request, depending on the policy.
- **Purchase (ECO.D.010):** Issue a full refund within X₁ if the customer has not used the product. Otherwise, decline the request or issue a partial refund.
- **Donation (ECO.D.010):** The recipient may issue a refund but has no obligation to do so.

The refund policy and terms of offer specify the values of X₁ and X₂. This service clause defines only the structure, not the values.

**Acceptance criterion:** Process the refund request within N banking days. Record the decision (approve / partial / decline) and its reason. Return the funds through the original payment channel.

## Main flow

```
Payer → Refund request (bot /cancel, form, or contact Sales)
      │
      ▼
Check window X₁ / X₂ ─────► Window expired ─► Decline with a reason
      │
      ▼
Check reason (optional) ──► Ineligible reason ─► Decline
      │
      ▼
Calculate the amount:
   - Full refund (within X₁)    → 100% of the payment
   - Partial refund (within X₂) → pro rata under the policy
      │
      ▼
Process through the payment channel ─► Debit recipient ─► Credit payer
      │                                                   (T+N banking days)
      ▼
Update status:
   - ECO.D.011: cancel event (for subscriptions)
   - finance.payments: status "refunded" / "partial-refund"
   - ECO.D.012: Return bonus credits under the balance rules, not in fiat currency
      │
      ▼
Notify the payer: "Refund of RUB N to payment channel Y. Expected credit: T+M days."
```

## Failure modes

| Class | Symptom | What happens | Recovery |
|-------|---------|--------------|----------|
| **Expired window** | The request arrives after X₁ (or X₂ for a partial refund) | Automatically decline the request and state when the window expired | Escalate to the Sales Manager for exceptions under the B2B contract |
| **Wrong channel** | The Payer uses channel A for payment but requests a refund to channel B | Decline the request. Payment systems require refunds through the original channel | Notify the Payer and ask them to resubmit the request for the original channel |
| **Partial refund with bonus credits** | The Payer uses both bonus credits (ECO.D.012) and money | Return the monetary portion through the payment channel. Return bonus credits under the balance rules, not as money | Process the two flows separately and send one notification with a breakdown |
| **Refund after a chargeback** | The Payer initiates a chargeback with the bank and also requests a refund | Do not refund twice. Prioritize the chargeback because the bank has already reversed the payment | Coordinate with the bank. If both go through, recover the duplicate payment from the Payer |
| **Refund after revenue sharing settlement** | The author or instructor has already received a share of the payment | Deduct the amount from the Stakeholder's next payout (see the chargeback logic in DP.SC.112) | Notify the Stakeholders and record the adjustment in the ledger |
| **Channel does not support refunds** | Telegram limits TG Stars cashback to returns in new Stars | Return new Stars rather than fiat currency | Notify the Payer in advance. Offer Platform points as an alternative |

## Links to other promises

- **Uses [ECO.D.010](ECO.D.010-payment-models.md)** — Refund rules differ for subscriptions, purchases, and donations.
- **Uses [ECO.D.011](ECO.D.011-retention-vs-cancel.md)** — A subscription refund generates a cancel event.
- **Uses [ECO.D.012](ECO.D.012-money-vs-balances.md)** — Monetary refunds and returns of bonus credits follow separate flows.
- **Related to [ECO.SC.001](ECO.SC.001-payment-receipt.md)** — The refund uses the original payment channel and the same SLA in banking days (T+N).
- **Related to [DP.SC.112](https://github.com/aisystant/PACK-digital-platform/blob/main/pack/digital-platform/08-service-clauses/DP.SC.112-subscription-billing.md)** — Covers cancellation and Stars refunds in the bot, and chargebacks against revenue shares.

## Out of scope

- The exact values of X₁ and X₂. Business policy sets them in the terms of offer, not in the Pack.
- LTV calculations that account for the refund rate. These belong in v2.
- Tax handling for refunds. A separate Service handles VAT refunds and tax return adjustments.

