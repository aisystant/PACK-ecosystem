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
  payment. The flow and failure modes cover common scenarios.
type: sc
valid_from: 2026-05-31
---

# [ECO.SC.002] Refund within X (full or partial)

## Promise

**Who it is for:** The payer (pilot or enterprise client), the sales manager (processes manual refunds), the accountant (records refunds), and the financial controller.

**Why:** A clear refund policy defines a window X. It protects the payer from losing money on a service they did not receive while limiting abuse.

**What the payer gets:**
- The option to request a **full refund** within window X₁ (typically 14 days after payment, or a 7-day grace period for the subscription).
- The option to request a **partial refund** within window X₂ > X₁ if they meet additional conditions (for example, for the unused portion of the subscription for the remaining months).
- A clear way to submit a request (`/cancel` in the bot, a form in the account, or the sales manager for B2B).
- A notification about the status of the request within N banking days.

**Invariant:** The following rules apply:
- **The subscription (ECO.D.010):** A full refund within the grace period (for example, 7 days after the charge). After that, the policy determines whether the payer gets a prorated refund for unused billing cycles or no refund.
- **Purchase (ECO.D.010):** A full refund within window X₁ if the payer has not used the product. Otherwise, the payer receives a partial refund or no refund.
- **Donation (ECO.D.010):** The recipient may issue a refund but is not required to do so.

The refund policy and the offer terms specify the exact values for X₁ and X₂. This service clause defines only their structure.

**Acceptance criterion:** Process the refund request within N banking days. Record the decision (approve / partial / decline) and the reason. Return the funds through the original payment channel.

## Main flow

```
Payer → Refund request (bot /cancel, form, or contact Sales)
       │
       ▼
Check window X₁ / X₂ ────────► Window expired ───────► Decline with reason
       │
       ▼
Check reason (optional) ─────► Unacceptable reason ─► Decline
       │
       ▼
Calculate amount:
   - full refund (within X₁)    → 100% of the payment
   - partial refund (within X₂) → prorated per the policy
       │
       ▼
Process through payment channel ─► Debit recipient ─► Credit payer
       │                                                (T+N banking days)
       ▼
Update status:
   - ECO.D.011 cancel event (for the subscription)
   - finance.payments: status "refunded" / "partial-refund"
   - ECO.D.012: handle bonuses under the balance rules, not in fiat currency
       │
       ▼
Notify payer: "Refund of N credited to channel Y, ETA T+M days"
```

## Failure modes

| Class | Symptom | What happens | Recovery |
|-------|---------|--------------|----------|
| **Expired window** | The request arrives after X₁ (or X₂ for a partial refund) | The system automatically declines the request and gives the date the window expired | Escalate to the sales manager for exceptions under the B2B contract |
| **Wrong channel** | The payer uses channel A to pay but requests a refund through channel B | The system declines the request because payment systems require refunds through the original channel | Notify the payer and have them resubmit the request for the original channel |
| **Partial refund with bonuses** | The payer used both bonuses (ECO.D.012) and money | Return the money through the payment channel and restore the bonuses under the balance rules without converting them to money | Process the two flows separately and send one notification with a breakdown |
| **Refund after a chargeback** | The payer initiates a chargeback with their bank and requests a refund at the same time | Do not refund twice. Give the chargeback priority because the bank has already taken back the funds | Coordinate with the bank. If both go through, recover the duplicate payment from the payer |
| **Refund after revenue sharing settlement** | The payment has already been distributed, and the author or instructor has received their share | Deduct the amount from the stakeholder's next payout (see the chargeback logic in DP.SC.112) | Notify the stakeholders and record the deduction in the ledger |
| **Channel does not support refunds** | Telegram limits TG Stars cashback to issuing new Stars | Issue the refund in new Stars, not in fiat currency | Notify the payer in advance. Offer platform points as an alternative |

## Relationship to other promises

- **Uses [ECO.D.010](ECO.D.010-payment-models.md)** — refund rules differ for the subscription, purchases, and donations.
- **Uses [ECO.D.011](ECO.D.011-retention-vs-cancel.md)** — a refund for the subscription triggers a cancel event.
- **Uses [ECO.D.012](ECO.D.012-money-vs-balances.md)** — refunding money and restoring bonuses are separate flows.
- **Related to [ECO.SC.001](ECO.SC.001-payment-receipt.md)** — the refund uses the original payment channel and the same banking-day SLA (T+N).
- **Related to [DP.SC.112](https://github.com/aisystant/PACK-digital-platform/blob/main/pack/digital-platform/08-service-clauses/DP.SC.112-subscription-billing.md)** — implements cancellation and Stars refunds in the bot and handles chargebacks against revenue sharing payouts.

## Out of scope

- Exact values for X₁ and X₂. The business sets them in the offer terms, not in the pack.
- LTV calculations that account for the refund rate. These belong in v2.
- Tax handling for refunds, such as VAT refunds and corrections to tax returns. A separate service handles this.

