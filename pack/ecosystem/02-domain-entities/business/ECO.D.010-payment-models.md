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

These are three canonical models for transactions between a payer and a recipient. All three involve a flow of money, but they differ in three ways: whether payments recur, whether they pay for a specific product or service, and how the payment amount is set.

| Class | Does it recur? | Does it pay for a specific product or service? | How is the amount set? |
|-------|---------------|------------------------------------------------|------------------------|
| **Subscription** (recurring subscription) | Yes (on a billing cycle, such as monthly or annually) | It pays for access to a bundle under a plan or tier | The amount is fixed per cycle or based on usage during the billing period |
| **Purchase** (one-off purchase) | No (a one-time transaction) | It pays for a specific product or service (a course, event, or file) | The recipient sets a price per unit |
| **Donation** (voluntary donation) | No (or the payer gives again at irregular intervals by choice) | No. It supports a cause, not a product | The payer chooses the amount |

## Distinction tests

Apply these tests to each payment:

1. **"Does the payment recur automatically on a schedule?"** Yes → subscription. No → purchase or donation.
2. **"Does the payment give the payer a specific product or service?"** Yes → subscription (access under a plan) or purchase. No → donation.
3. **"Who sets the amount: the recipient or the payer?"** The recipient (price list) → subscription or purchase. The payer → donation.

## Related concepts (do NOT confuse them)

- **Trial** — not a separate model, but a stage of the subscription: a free or conditional period before billing starts. Test: "Does it automatically convert to paid access?" Yes → trial → subscription. No → promotion or donation.
- **Credit** (deferred payment) — not a separate model, but a way to pay for a purchase or the subscription. The money moves later, but the obligation starts now. Test: "Does the recipient incur an obligation to provide the product right away?" Yes → purchase or subscription with deferred payment.
- **Gift** — one person pays and another receives access. Test: "Are the payer and the person who receives access the same?" No → a gift purchase or gift subscription, not a separate model.
- **Bonuses / points** — balance tracking, not a payment transaction. See ECO.D.012.

## Applicability

The distinction applies to all money flows in the intelligence development ecosystem:
- The subscription (recurring) → payment receipt flow in ECO.SC.001.
- Seminars and events (one-off) → also ECO.SC.001.
- Support for a project or author (donation) → record separately, with no obligation on the recipient.

Use this distinction when designing billing flows. Classifying a purchase as a subscription, or vice versa, distorts retention metrics and breaks refund handling (ECO.SC.002).

## Related entries

- [ECO.D.011](ECO.D.011-retention-vs-cancel.md) — retention signal ≠ cancellation (applies to the subscription).
- [ECO.D.012](ECO.D.012-money-vs-balances.md) — payment transaction ≠ balance tracking.
- [ECO.SC.001](ECO.SC.001-payment-receipt.md) — Funds reach the recipient's bank account within N banking days.
- [ECO.SC.002](ECO.SC.002-refund-policy.md) — Refund within X (full or partial).
- [DP.SC.112](https://github.com/aisystant/PACK-digital-platform/blob/main/pack/digital-platform/08-service-clauses/DP.SC.112-subscription-billing.md) — how the platform implements subscription billing.

