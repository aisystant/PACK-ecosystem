---
epistemic_stage: initial
id: ECO.D.012
name: Monetary Transaction ≠ Balance Tracking
related:
  see_also:
  - DP.SC.105
  - DP.SC.112
  - ECO.D.010
  - ECO.D.011
s2r_families:
- F7
status: draft
trust: draft
type: distinction
valid_from: 2026-05-31
---

# ECO.D.012: Monetary Transaction ≠ Balance Tracking

## Distinction

These are two ways to track transfers between parties. Mixing them up leads to errors in accounting, tax reporting, and billing flow design.

| Class | What moves | Accounting record | Taxable event | Cash-out to fiat |
|-------|------------|-------------------|---------------|------------------|
| **Monetary Transaction** | Money (fiat or crypto used as a means of payment) | Yes — a ledger entry for revenue or expense | Yes (VAT or income tax, depending on the jurisdiction) | Not needed for payments already in fiat |
| **Balance Tracking** | Internal units (points, bonuses, referral rewards, loyalty credits) | No — internal units move without a cash flow | No, until the units convert to fiat or are exchanged for goods at a non-market price | Rules prohibit or restrict cash-out |

**Monetary Transaction** — money changes hands. Examples include a subscription payment, a one-time course purchase, a payout to an author, a refund to a buyer, and the purchase of a gift card with fiat.

**Balance Tracking** — internal units move without a cash flow. Examples include awarding points for activity, granting a referral bonus, crediting someone for referring a friend, and deducting bonuses to cover part of a course payment.

## Distinction Tests

Apply these tests to each transfer of units:

1. **Does the operation create a ledger entry for revenue or expense?** Yes → Monetary Transaction. No → Balance Tracking.
2. **Can you cash out the unit to fiat, for example by withdrawing it to a bank account or converting it to another currency?** Yes → Monetary Transaction or a similar operation (requires ArchGate). No → Balance Tracking.
3. **Does the operation trigger a taxable event for either party?** Yes → Monetary Transaction. No → Balance Tracking until conversion.

## Boundary: Bonuses Are Not Money

**Bonuses are not money, even when you can use them to pay.** Using bonuses is a Balance Tracking operation, not a Monetary Transaction:

- The Platform records the bonus deduction and the resulting Factory effect, such as access to a course or a discount on the next payment.
- The accounting ledger records a Monetary Transaction only if the recipient receives fiat for the bonuses, such as when the Platform pays an author in money for a purchase made with bonuses.
- The bonus-to-fiat conversion rate (1 point ≈ $0.01 in [DP.SC.112](https://github.com/aisystant/PACK-digital-platform/blob/main/pack/digital-platform/08-service-clauses/DP.SC.112-subscription-billing.md)) is an internal billing rule, not a market price.

**Implication:** Track points and bonuses in a separate schema (`finance.points` / `point_balances`). Keep them out of the Monetary Transaction ledger (`finance.payments`). When a customer cancels or receives a refund, restore bonuses under the balance rules, not the refund rules (ECO.SC.002).

## Related Cases (Do Not Confuse)

- **Crypto as a means of payment** — treat it as a Monetary Transaction if you treat the crypto as a fiat equivalent (for example, USDC or USDT). Tax treatment depends on the jurisdiction.
- **Crypto as an asset** — account for it as an asset you hold, not as a transaction.
- **Gift card** — buying a gift card is a Monetary Transaction. Redeeming it is Balance Tracking.

## Applicability

Apply this Distinction when designing:
- billing flows: separate `payments` from `points` at the database schema level,
- accounting integrations: export only Monetary Transactions to the accounting system,
- MRR and ARR metrics: count only Monetary Transactions and track bonuses separately under the “balance-led-engagement” metric,
- refund scenarios: distinguish cash refunds from bonus restoration.

## Related Items

- [ECO.D.010](ECO.D.010-payment-models.md) — subscription ≠ purchase ≠ donation (classes of Monetary Transactions).
- [ECO.D.011](ECO.D.011-retention-vs-cancel.md) — retention signal ≠ cancellation.
- [ECO.SC.002](ECO.SC.002-refund-policy.md) — Refund within X (full or partial) (a refund is a cash flow, not a balance adjustment).
- [DP.SC.112](https://github.com/aisystant/PACK-digital-platform/blob/main/pack/digital-platform/08-service-clauses/DP.SC.112-subscription-billing.md) — implementation (`finance.payments` and points as an alternative way to pay).

