# Business sub-domain (v1 mini)

> **Initial, limited version** of the business sub-domain within PACK-ecosystem.
>
> **Purpose:** Provide an ontological foundation for current payment work without creating a full PACK-business too soon. The terminology is still evolving. LTV, ARPU, and cohort analytics require a GDPR account deletion mechanism (B-004 in the Backlog), so v1 excludes them.

## Artifact catalog

| ID | Type | Name | File |
|----|-----|-------|------|
| **ECO.D.010** | Distinction | Subscription ≠ Purchase ≠ Donation | [ECO.D.010-payment-models.md](ECO.D.010-payment-models.md) |
| **ECO.D.011** | Distinction | Retention signal ≠ Cancellation | [ECO.D.011-retention-vs-cancel.md](ECO.D.011-retention-vs-cancel.md) |
| **ECO.D.012** | Distinction | Transaction for consideration ≠ Balance tracking | [ECO.D.012-money-vs-balances.md](ECO.D.012-money-vs-balances.md) |
| **ECO.SC.001** | Service Clause | Funds reach the recipient's bank account within N banking days | [ECO.SC.001-payment-receipt.md](ECO.SC.001-payment-receipt.md) |
| **ECO.SC.002** | Service Clause | Refund within X (full or partial) | [ECO.SC.002-refund-policy.md](ECO.SC.002-refund-policy.md) |

## What v1 excludes (deferred to v2)

- **LTV / ARPU / cohort analytics** — require a GDPR account deletion mechanism (B-004).
- **Unit economics by channel** (CAC, payback period, contribution margin) — the terminology is not yet stable.
- **Revenue Sharing details** — DP.SC.112 describes Revenue Sharing. V2 adds the full Stakeholder Ontology.
- **Tax model** — a separate area covering jurisdictions, accounting entries, and tax returns.
- **Ontology for B2B subscriptions** — Path C in DP.SC.112 describes the Flow. V2 adds the full contract model.

## When to migrate to the full PACK-business v2

Triggers:
1. B-004 supports account deletion and erases retention history. The GDPR note in ECO.D.011 then describes actual behavior rather than a promise.
2. At least five payment initiatives use LTV, ARPU, and churn consistently, with no terminology drift in the DS Repository.
3. At least two new sub-domains emerge, such as tax accounting and B2B contracts. This calls for a separate business Pack.

During Migration, move the five Artifacts in this folder to the new PACK-business as `BIZ.D.001-005` / `BIZ.SC.001-002` or use the approved prefix. Leave a pointer here.

## Conventions

- **SC layer:** `L7-Business` is a new layer for the business Domain. It does not overlap with L2-Platform or L4-Personal in DP.
- **Prefix:** Use `ECO.D.NNN` (starting at 010) or `ECO.SC.NNN` (a new class in PACK-ecosystem, starting at 001).
- **s2r_families:** All v1 Artifacts belong to `F7` (Business — Entrepreneur × Creation System).

## Relationships

- Upstream: PACK-ecosystem (this Pack).
- Cross-Pack: PACK-digital-platform (`DP.SC.112` subscription billing, `DP.SC.121` PII boundaries).
- Downstream: DS-ecosystem-development (payment work).

