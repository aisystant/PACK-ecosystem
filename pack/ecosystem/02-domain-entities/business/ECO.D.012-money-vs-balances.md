---
epistemic_stage: initial
id: ECO.D.012
name: Transaction for consideration ≠ Balance tracking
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

# ECO.D.012: Transaction for consideration ≠ Balance tracking

## Distinction

These are two different ways to account for units moving between parties. Mixing them up leads to errors in accounting, tax reporting, and billing flow design.

| Class | What moves | Accounting trail | Taxable event | Cash-out to fiat |
|-------|------------|------------------|---------------|------------------|
| **Transaction for consideration** | Money (fiat or crypto used as a means of payment) | Yes — a journal entry records revenue or an expense | Yes (VAT or income tax, depending on the jurisdiction) | Not needed — already in fiat |
| **Balance tracking** | Internal units (points, bonuses, referral credits, loyalty credits) | No — internal units move without a cash flow | No (until conversion to fiat or exchange for goods at an off-market price) | Prohibited or restricted by the rules |

**Transaction for consideration** — money changes hands. Examples: a subscription payment, a one-time course purchase, a payout to an author, a refund to a buyer, or a gift card purchase in fiat.

**Balance tracking** — internal units move without a cash flow. Examples: awarding points for activity, awarding a referral bonus, crediting someone for referring a friend, or redeeming bonuses to cover part of a course price.

## Distinction tests

Apply these tests to every operation that moves units:

1. **“Does the operation appear in the accounts (as a journal entry for revenue or an expense)?”** Yes → transaction for consideration. No → balance tracking.
2. **“Can the unit be cashed out to fiat (for example, to a bank account or into another currency)?”** Yes → transaction for consideration or similar (requires ArchGate). No → balance tracking.
3. **“Does the operation trigger a taxable event for either party?”** Yes → transaction for consideration. No → balance tracking (until conversion).

## Boundary: Bonuses are not money

**Bonuses are not money, even if users can “pay” with them** — redemption is still a balance operation, not a transaction for consideration:

- The platform records the bonus debit and the resulting Factory effect (course access or a discount on the next payment).
- The platform records a transaction for consideration in the accounts only if the recipient receives fiat from the conversion (for example, the author receives a cash payout for a purchase made with bonuses).
- The bonus-to-fiat conversion rate (1 point ≈ $0.01 in [DP.SC.112](https://github.com/aisystant/PACK-digital-platform/blob/main/pack/digital-platform/08-service-clauses/DP.SC.112-subscription-billing.md)) is an internal billing rule, not a market price.

**Implication:** Track points and bonuses in a separate schema (`finance.points` / `point_balances`). Keep them out of the transaction journal (`finance.payments`). For cancellations and refunds, restore bonuses under the balance rules, not the refund rules (ECO.SC.002).

## Related concepts (do NOT confuse)

- **Crypto as a means of payment** — a transaction for consideration if treated as a fiat equivalent (USDC, USDT). Tax treatment depends on the jurisdiction.
- **Crypto as an asset** — accounting for a held asset, not a transaction.
- **Gift card** — buying a gift card is a transaction for consideration; redeeming it is a balance operation.

## Applicability

Use this Distinction when designing:
- billing flows (separate `payments` from `points` at the database schema level),
- accounting integrations (export only transactions for consideration to the accounting system),
- MRR and ARR metrics (count only transactions for consideration and track bonuses separately under “balance-led-engagement”),
- refund scenarios (distinguish a cash refund from restoring bonuses).

## Related entries

- [ECO.D.010](ECO.D.010-payment-models.md) — subscription ≠ purchase ≠ donation (classes of transactions for consideration).
- [ECO.D.011](ECO.D.011-retention-vs-cancel.md) — retention signal ≠ cancellation.
- [ECO.SC.002](ECO.SC.002-refund-policy.md) — Refund within X (full or partial). A refund is a cash flow, not a balance operation.
- [DP.SC.112](https://github.com/aisystant/PACK-digital-platform/blob/main/pack/digital-platform/08-service-clauses/DP.SC.112-subscription-billing.md) — implementation (`finance.payments`, points as an alternative means of payment).

