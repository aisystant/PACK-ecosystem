---
epistemic_stage: initial
id: ECO.D.010
name: Subscription ≠ Purchase ≠ Donation
related:
  see_also:
  - DP.SC.112
  - ECO.D.011
  - ECO.D.012
  - ECO.SC.001
  - ECO.SC.002
s2r_families:
- F7
status: draft
trust: draft
type: distinction
valid_from: 2026-05-31
---

# ECO.D.010: Subscription ≠ Purchase ≠ Donation

## Distinction

These are three canonical models for monetary transactions between a payer and a recipient. All three involve a flow of money, but they differ in three ways: whether payments recur, whether they are tied to a specific product or service, and how the amount is set.

| Class | Does it recur? | Is it tied to a specific product or service? | How is the amount set? |
|-------|----------------|----------------------------------------------|------------------------|
| **Subscription** (recurring subscription) | Yes, on a billing cycle, such as monthly or annually | Access to a package under a plan or tier | Fixed per billing cycle or based on usage during the billing period |
| **Purchase** (one-off purchase) | No, it is a one-time transaction | A specific product or service, such as a course, event, or file | The recipient sets a price per unit |
| **Donation** (voluntary donation) | No, or only when the payer chooses to give again | No. The payment supports a cause rather than buying a product | The payer chooses the amount |

## Distinction Tests

Apply these tests to each payment:

1. **“Does the payment recur automatically on a schedule?”** Yes → subscription. No → purchase or donation.
2. **“Is the payment tied to a specific product or service that the payer receives?”** Yes → subscription (access under a plan) or purchase. No → donation.
3. **“Does the recipient or the payer set the amount?”** Recipient (price list) → subscription or purchase. Payer → donation.

## Related Concepts (Do NOT Confuse)

- **Trial** — a stage of a subscription, not a separate model. It is a free or conditional period before billing starts. Test: “Does the trial automatically convert to paid access?” Yes → trial → subscription. No → promotion or donation.
- **Credit** (deferred payment) — a way to pay for a purchase or subscription, not a separate model. The obligation arises now, but the money moves later. Test: “Is the recipient already obligated to provide the product?” Yes → purchase or subscription with deferred payment.
- **Gift** — one person pays and another receives access. Test: “Are the payer and the person who receives access the same?” No → a gift purchase or subscription, not a separate model.
- **Bonuses / points** — balance tracking, not a monetary transaction. See ECO.D.012.

## Applicability

This Distinction applies to all flows of money in the Intelligence Development Ecosystem:
- BR subscription (recurring) → payment receipt flow in ECO.SC.001.
- Seminars and events (one-off) → also ECO.SC.001.
- Support for a project or author (donation) → track separately, with no obligation for the recipient.

Use this Distinction when designing billing flows. Treating a purchase as a subscription, or vice versa, breaks retention metrics and refund handling (ECO.SC.002).

## Related Entries

- [ECO.D.011](ECO.D.011-retention-vs-cancel.md) — a retention signal is not the same as cancellation (applies to subscriptions).
- [ECO.D.012](ECO.D.012-money-vs-balances.md) — a monetary transaction is not the same as balance tracking.
- [ECO.SC.001](ECO.SC.001-payment-receipt.md) — Funds reach the recipient's bank account within N banking days.
- [ECO.SC.002](ECO.SC.002-refund-policy.md) — Refund within X (full or partial).
- [DP.SC.112](https://github.com/aisystant/PACK-digital-platform/blob/main/pack/digital-platform/08-service-clauses/DP.SC.112-subscription-billing.md) — how the Platform implements subscription billing.

