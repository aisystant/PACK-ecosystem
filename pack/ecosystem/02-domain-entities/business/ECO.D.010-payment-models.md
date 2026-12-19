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

These are three canonical models for transactions between a payer and a recipient. All three involve money flows, but they differ in three ways: whether payment recurs, whether it is tied to a specific product or service, and how the amount is set.

| Class | Does it recur? | Is it tied to a specific product or service? | How is the amount set? |
|-------|---------------|-----------------------------------------------|------------------------|
| **Subscription** (recurring subscription) | Yes (on a billing cycle, such as monthly or annually) | Access to a bundle under a plan or tier | A fixed amount per cycle or a usage-based charge per billing period |
| **Purchase** (one-off purchase) | No (a one-off transaction) | A specific product or service, such as a course, event, or file | A set price per unit |
| **Donation** (voluntary donation) | No, or only when the payer chooses to donate again | No. It supports a cause rather than paying for a product. | The payer chooses the amount |

## Distinction Tests

Apply these tests to each payment:

1. **“Does the payment recur automatically on a schedule?”** Yes → subscription. No → purchase or donation.
2. **“Is the payment tied to a specific product or service that the payer receives?”** Yes → subscription (access under a plan) or purchase. No → donation.
3. **“Who sets the amount: the recipient or the payer?”** Recipient (price list) → subscription or purchase. Payer → donation.

## Related Concepts (Do NOT Confuse)

- **Trial** — a stage of a subscription, not a separate model. It offers free or conditional access before billing begins. Test: “Does it automatically switch to paid access?” Yes → trial → subscription. No → promotion or donation.
- **Credit** (deferred payment) — a way to pay for a purchase or subscription, not a separate model. The payment comes later, but the obligation starts now. Test: “Does the recipient take on an obligation to provide the product immediately?” Yes → purchase or subscription with deferred payment.
- **Gift** — one person pays for a purchase and another receives it. Test: “Are the payer and the person who gets access the same?” No → a gift purchase or gift subscription, not a separate model.
- **Bonuses / points** — balance tracking, not a money transaction. See ECO.D.012.

## Applicability

This distinction applies to all money flows in the intelligence development ecosystem:
- IWE Workshop subscription (recurring) → payment receipt flow in ECO.SC.001.
- Seminars and events (one-off) → also covered by ECO.SC.001.
- Support for a project or author (donation) → tracked separately, with no obligation for the recipient.

Use this distinction when designing billing flows. Misclassifying a purchase as a subscription or vice versa distorts retention metrics and breaks refund handling (ECO.SC.002).

## Related Entries

- [ECO.D.011](ECO.D.011-retention-vs-cancel.md) — a retention signal is not a cancellation (applies to subscriptions).
- [ECO.D.012](ECO.D.012-money-vs-balances.md) — a money transaction is not balance tracking.
- [ECO.SC.001](ECO.SC.001-payment-receipt.md) — Funds reach the recipient's bank account within N banking days.
- [ECO.SC.002](ECO.SC.002-refund-policy.md) — Refund within X (full or partial).
- [DP.SC.112](https://github.com/aisystant/PACK-digital-platform/blob/main/pack/digital-platform/08-service-clauses/DP.SC.112-subscription-billing.md) — implementation of the subscription channel on the platform.

