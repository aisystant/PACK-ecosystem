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

Three standard payment models describe transactions between a payer and a recipient. All three involve money flows, but they differ along three axes: whether the payment recurs, whether it is tied to a specific product or service, and how the amount is set.

| Class | Does it recur? | Is it tied to a specific product or service? | How is the amount set? |
|-------|----------------|----------------------------------------------|------------------------|
| **Subscription** (recurring subscription) | Yes (on a billing cycle, such as monthly or annually) | Access to a bundle under a plan or tier | Fixed per billing cycle or based on usage during the billing period |
| **Purchase** (one-off purchase) | No (a one-time transaction) | A specific product or service (a course, event, or file) | The recipient sets a price per unit |
| **Donation** (voluntary donation) | No, or irregularly at the payer's discretion | No. The payment supports a cause rather than buying a product or service. | The payer chooses the amount |

## Distinction Tests

Apply these tests to each payment:

1. **Does the payment recur automatically on a schedule?** Yes → subscription. No → purchase or donation.
2. **Does the payer receive a specific product or service in exchange for the payment?** Yes → subscription (access under a plan) or purchase. No → donation.
3. **Who sets the amount: the recipient or the payer?** Recipient (using a price list) → subscription or purchase. Payer → donation.

## Related Concepts (Do Not Confuse)

- **Trial** — a subscription stage, not a separate payment model. It is a free or conditional period before billing starts. Test: **Does it automatically convert to a paid subscription?** Yes → trial → subscription. No → promotion or donation.
- **Credit** (deferred payment) — a way to pay for a purchase or subscription, not a separate payment model. The obligation starts now, but the money changes hands later. Test: **Does the recipient take on an immediate obligation to provide the product?** Yes → purchase or subscription with deferred payment.
- **Gift** — one person pays and another receives the product or access. Test: **Are the payer and the person who gets access the same?** No → a gift purchase or gift subscription, not a separate payment model.
- **Bonuses / points** — balance accounting, not a payment transaction. See ECO.D.012.

## Applicability

All money flows in the Intelligence Development Ecosystem:
- BR subscription (recurring) → ECO.SC.001 receipt flow.
- Seminars and events (one-off) → also ECO.SC.001.
- Support for a project or author (donation) → track separately, with no obligation for the recipient.

Use this Distinction when designing billing flows. Classifying a purchase as a subscription, or vice versa, distorts retention metrics and breaks refund handling (ECO.SC.002).

## Related Entries

- [ECO.D.011](ECO.D.011-retention-vs-cancel.md) — a retention signal is not a cancellation (applies to subscriptions).
- [ECO.D.012](ECO.D.012-money-vs-balances.md) — a payment transaction is not balance accounting.
- [ECO.SC.001](ECO.SC.001-payment-receipt.md) — funds reach the account within N days.
- [ECO.SC.002](ECO.SC.002-refund-policy.md) — refund within X.
- [DP.SC.112](https://github.com/aisystant/PACK-digital-platform/blob/main/pack/digital-platform/08-service-clauses/DP.SC.112-subscription-billing.md) — how the Platform implements subscription billing.

