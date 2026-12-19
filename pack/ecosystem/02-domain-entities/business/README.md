# Business sub-domain (v1 mini)

> **Mini v1** of the business sub-domain within PACK-ecosystem.
>
> **Purpose:** Provide an ontological foundation for active payment work without creating a full PACK-business prematurely. The terminology is still evolving. LTV, ARPU, and cohort analytics require a GDPR-compliant account deletion mechanism (backlog item B-004), so v1 excludes them.

## Artifact catalog

| ID | Type | Name | File |
|----|-----|------|------|
| **ECO.D.010** | Distinction | Subscription ≠ Purchase ≠ Donation | [ECO.D.010-payment-models.md](ECO.D.010-payment-models.md) |
| **ECO.D.011** | Distinction | Retention signal ≠ Cancellation | [ECO.D.011-retention-vs-cancel.md](ECO.D.011-retention-vs-cancel.md) |
| **ECO.D.012** | Distinction | Transaction for consideration ≠ Balance tracking | [ECO.D.012-money-vs-balances.md](ECO.D.012-money-vs-balances.md) |
| **ECO.SC.001** | Service Clause | Funds reach the recipient's bank account within N banking days | [ECO.SC.001-payment-receipt.md](ECO.SC.001-payment-receipt.md) |
| **ECO.SC.002** | Service Clause | Refund within X (full or partial) | [ECO.SC.002-refund-policy.md](ECO.SC.002-refund-policy.md) |

## What v1 does NOT include (deferred to v2)

- **LTV / ARPU / cohort analytics** — require an account deletion mechanism (GDPR backlog item B-004).
- **Unit economics by channel** (CAC, payback period, contribution margin) — the terminology is still evolving.
- **Revenue Sharing details** — DP.SC.112 describes Revenue Sharing. The full Stakeholder ontology is in scope for v2.
- **Tax model** — a separate slice that covers jurisdictions, accounting entries, and tax returns.
- **B2B ontology for corporate subscriptions** — Path C in DP.SC.112 describes the flow. The full contract model is in scope for v2.

## When to migrate to the full PACK-business v2

Triggers:
1. B-004 is complete: account deletion also erases retention history. The GDPR note in ECO.D.011 can then describe an implemented capability rather than a promise.
2. LTV, ARPU, and churn terminology is stable across at least five payment-related efforts, with no drift in the DS Repository.
3. At least two new sub-domains emerge (for example, tax accounting and B2B contracts), creating a need to separate the business domain from ECO.

During Migration, move the five Artifacts in this folder to the new PACK-business under `BIZ.D.001-005` / `BIZ.SC.001-002` (or the prefix adopted for the new Pack). Leave a pointer here.

## Convention

- **SC layer:** `L7-Business` (a new layer for the business domain that does not overlap with L2-Platform or L4-Personal in DP).
- **Prefix:** `ECO.D.NNN` (D numbering starts at 010) / `ECO.SC.NNN` (the first IDs for a new class in PACK-ecosystem).
- **s2r_families:** All v1 Artifacts belong to `F7` (Business — Entrepreneur × Creation System).

## Relationships

- Upstream: PACK-ecosystem (this Pack).
- Cross-Pack: PACK-digital-platform (`DP.SC.112` subscription-billing, `DP.SC.121` PII boundaries).
- Downstream: DS-ecosystem-development (payment work).

