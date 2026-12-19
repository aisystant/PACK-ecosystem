---
epistemic_stage: initial
id: ECO.D.012
name: Paid Transaction ≠ Balance Tracking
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

# ECO.D.012: Paid Transaction ≠ Balance Tracking

## Distinction

These are two ways to track the movement of units between parties. Mixing them up leads to errors in accounting, tax reporting, and billing flow design.

| Class | What moves | Accounting trail | Taxable event | Cash-out to fiat |
|-------|------------|------------------|---------------|------------------|
| **Paid Transaction** | Money (fiat or crypto used as a means of payment) | Yes — a journal entry for revenue or an expense | Yes (VAT or income tax, depending on the jurisdiction) | Not needed — already in fiat |
| **Balance Tracking** | Internal units (points, bonuses, referral rewards, loyalty credits) | No — internal units move without a cash flow | No (until the units convert to fiat or to goods at a non-market price) | The rules prohibit or restrict it |

**Paid Transaction** — money changes hands. Examples: a subscription payment, a one-time course purchase, a payout to an author, a refund to a buyer, and a gift card purchase paid for in fiat.

**Balance Tracking** — internal units move without a cash flow. Examples: awarding points for activity, granting a referral bonus or credits for referring a friend, and deducting bonuses to cover part of a course price.

## Distinction tests

Apply these tests whenever units move:

1. **“Does the operation appear in the accounting records (as a journal entry for revenue or an expense)?”** Yes → Paid Transaction. No → Balance Tracking.
2. **“Can the holder cash out the unit to fiat (to a bank account or into another currency)?”** Yes → Paid Transaction or similar (requires ArchGate). No → Balance Tracking.
3. **“Does the operation trigger a taxable event for either party?”** Yes → Paid Transaction. No → Balance Tracking (until conversion).

## Boundary: bonuses are not money

**Bonuses are not money, even if the Platform accepts them as “payment.”** This is still a balance operation, not a Paid Transaction:

- The Platform records the bonus deduction and the Factory effect at the same time (course access or a discount on the next payment).
- The Platform records a Paid Transaction in its accounts only if the recipient receives the value of the bonuses in fiat (for example, when the Platform pays an author in money for a purchase made with bonuses).
- The rate for converting bonuses to fiat (1 point ≈ $0.01 in [DP.SC.112](https://github.com/aisystant/PACK-digital-platform/blob/main/pack/digital-platform/08-service-clauses/DP.SC.112-subscription-billing.md)) is an internal billing rule, not a market price.

**Implication:** Track points and bonuses in a separate schema (`finance.points` / `point_balances`). Keep them out of the Paid Transaction journal (`finance.payments`). For cancellations and refunds, return bonuses under the balance rules, not the refund rules (ECO.SC.002).

## Related concepts (do NOT confuse them)

- **Crypto as a means of payment** — a Paid Transaction if the parties treat the crypto as a fiat equivalent (USDC, USDT). Tax treatment depends on the jurisdiction.
- **Crypto as an asset** — held-asset accounting, not a transaction.
- **Gift card** — a Paid Transaction at purchase, Balance Tracking at redemption.

## Applicability

Use this distinction when designing:
- billing flows (separate `payments` from `points` at the database schema level),
- accounting integrations (export only Paid Transactions to the accounting system),
- MRR/ARR metrics (count only Paid Transactions; track bonuses separately with the “balance-led-engagement” metric),
- refund scenarios (distinguish cash refunds from the return of bonuses).

## Related references

- [ECO.D.010](ECO.D.010-payment-models.md) — subscription ≠ purchase ≠ donation (classes of Paid Transactions).
- [ECO.D.011](ECO.D.011-retention-vs-cancel.md) — retention signal ≠ cancellation.
- [ECO.SC.002](ECO.SC.002-refund-policy.md) — refund for X (a refund is a cash flow, not a balance operation).
- [DP.SC.112](https://github.com/aisystant/PACK-digital-platform/blob/main/pack/digital-platform/08-service-clauses/DP.SC.112-subscription-billing.md) — implementation (`finance.payments`, points as an alternative means of payment).

