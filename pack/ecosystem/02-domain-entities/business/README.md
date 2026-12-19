# Business sub-domain (v1 mini)

> **Minimal v1** of the business sub-domain within PACK-ecosystem.
>
> **Purpose:** Give current payment work a shared ontology without creating a full PACK-business too early. The terminology is still evolving. LTV, ARPU, and cohort analytics require a GDPR account deletion mechanism (B-004 in the Backlog), so v1 excludes them.

## Artifact Catalog

| ID | Type | Name | File |
|----|------|------|------|
| **ECO.D.010** | Distinction | Subscription ≠ Purchase ≠ Donation | [ECO.D.010-payment-models.md](ECO.D.010-payment-models.md) |
| **ECO.D.011** | Distinction | Retention Signal ≠ Cancellation | [ECO.D.011-retention-vs-cancel.md](ECO.D.011-retention-vs-cancel.md) |
| **ECO.D.012** | Distinction | Paid Transaction ≠ Balance Tracking | [ECO.D.012-money-vs-balances.md](ECO.D.012-money-vs-balances.md) |
| **ECO.SC.001** | Service Clause | Funds Reach the Account Within N Banking Days | [ECO.SC.001-payment-receipt.md](ECO.SC.001-payment-receipt.md) |
| **ECO.SC.002** | Service Clause | Full or Partial Refund Within X | [ECO.SC.002-refund-policy.md](ECO.SC.002-refund-policy.md) |

## What v1 Does NOT Include (Deferred to v2)

- **LTV / ARPU / cohort analytics** — require an account deletion mechanism (GDPR item B-004).
- **Unit economics by channel** (CAC, payback period, contribution margin) — the terminology is still evolving.
- **Revenue Sharing details** — DP.SC.112 describes Revenue Sharing. The full Stakeholder ontology comes in v2.
- **Tax model** — a separate area covering jurisdictions, accounting entries, and tax returns.
- **B2B ontology for corporate subscriptions** — Path C in DP.SC.112 describes the flow. The full contract model comes in v2.

## When to Migrate to the Full PACK-business v2

Triggers:
1. B-004 is complete: account deletion erases retention history, so the GDPR note in ECO.D.011 documents an implemented capability rather than a promise.
2. At least five payment efforts use LTV, ARPU, and churn consistently, with no terminology drift in the DS Repository.
3. At least two new sub-domains emerge (for example, tax accounting and B2B contracts), so the business sub-domain needs its own Pack outside ECO.

During Migration, move the five Artifacts in this folder to the new PACK-business as `BIZ.D.001-005` / `BIZ.SC.001-002` (or use the agreed prefix). Leave a pointer here.

## Conventions

- **SC Layer:** `L7-Business` (a new Layer for the business Domain; it does not overlap with L2-Platform or L4-Personal in DP).
- **Prefix:** `ECO.D.NNN` (D numbering starts at 010) / `ECO.SC.NNN` (the first numbering sequence for this new class in PACK-ecosystem).
- **s2r_families:** All v1 Artifacts belong to `F7` (Business — Entrepreneur × Creation System).

## Relationships

- Upstream: PACK-ecosystem (this Pack).
- Cross-Pack: PACK-digital-platform (`DP.SC.112` subscription billing, `DP.SC.121` PII boundaries).
- Downstream: payment work in DS-ecosystem-development.

