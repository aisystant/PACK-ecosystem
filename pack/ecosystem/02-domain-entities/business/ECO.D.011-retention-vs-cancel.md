---
epistemic_stage: initial
id: ECO.D.011
name: Retention signal ≠ Cancel
related:
  see_also:
  - DP.SC.121 (PII boundaries)
  - DP.SC.112
  - ECO.D.010
  - ECO.D.012
s2r_families:
- F7
status: draft
trust: draft
type: distinction
valid_from: 2026-05-31
---

# ECO.D.011: Retention signal ≠ Cancel

## Distinction

These two types of signals describe a payer's status in a subscription model. Confusing them distorts churn metrics and leads to incorrect conclusions about payer behavior.

| Class | Nature of the signal | Source | Action by the payer |
|-------|----------------|----------|--------------------------------|
| **Retention signal** | Activity or a renewal payment during the period | Bot, platform, billing system | No explicit action required. Automatic renewal or continued use is enough. |
| **Cancel** | Explicit end to the subscription relationship | The payer clicks “Unsubscribe,” the bank reverses the transaction, or the payer sends `/cancel` to the chatbot | The payer or a system must take explicit action, such as a chargeback. |

A **Retention signal** is a derived indicator that the person remains in the system. It draws on:
- whether the last bot or app session occurred within the past N days,
- how much the person uses the product (views, actions, slot_logged),
- whether a renewal payment occurs in the current billing cycle.

**Cancel** is an atomic event that marks the end of the subscription relationship. It has a timestamp and a reason (user-initiated, payment-failed, fraud, gdpr-erasure, and others).

## Distinction tests

1. **Can a user count as retained without taking explicit action?** Yes. Automatic subscription renewal and occasional visits still count as retention.
2. **Can a user's subscription end without a pre-cancel signal?** Yes. Silent churn can occur if the bank revokes the card, the subscription expires without automatic renewal, or the billing system fails.
3. **Can you reconstruct retention from logs after the fact?** Yes. Retention is a metric derived from activity_log. Cancel is a timestamped event that you cannot infer from activity alone.

## GDPR note

> Store retention data in line with the PII boundaries in [DP.SC.121](https://github.com/aisystant/PACK-digital-platform/blob/main/pack/digital-platform/08-service-clauses/DP.SC.121-ontology-grounded-answers.md).
>
> When processing a `right-to-be-forgotten` request (B-004 in the Backlog), **delete the data subject's retention history along with their PII**. This includes `activity_log` events, payment history linked to ory_id, and all derived per-user Aggregates.
>
> Keep **cohort-level** caches and derived metrics (W{N}-cohort retention Aggregates and MRR/ARR by segment with no links to individual users) only in anonymized form. It must not be possible to reidentify the data subject.
>
> Record Cancel events with the reason `gdpr-erasure`. Keep enough metadata to verify the deletion in an Audit, but do not include PII.

## Related concepts (do NOT confuse)

- **Churn** = the proportion of a cohort with a Cancel event during a period. It is a metric, not a signal.
- **Inactive** ≠ Cancel. Inactive means there is no retention signal and no explicit Cancel event. A rule can turn inactivity into churn. For example, 90 days of inactivity can trigger a forced downgrade.
- **Pause / Suspend** means the subscription is on hold. It is not Cancel because the relationship continues. It is not retention because billing is on hold. It is a separate class.

## Applicability

Use this Distinction when:
- designing MRR, ARR, and churn metrics and deciding what to count or exclude,
- configuring retention notifications to respond only to retention signals, not to Cancel events,
- processing GDPR requests and deciding what to delete or anonymize,
- separating silent churn from voluntary churn in reports for the pilot.

## Related entries

- [ECO.D.010](ECO.D.010-payment-models.md) — subscription ≠ purchase ≠ donation. Retention and Cancel apply to subscriptions.
- [ECO.D.012](ECO.D.012-money-vs-balances.md) — transaction for payment ≠ balance tracking.
- [DP.SC.121](https://github.com/aisystant/PACK-digital-platform/blob/main/pack/digital-platform/08-service-clauses/DP.SC.121-ontology-grounded-answers.md) — PII boundaries.
- [DP.SC.112](https://github.com/aisystant/PACK-digital-platform/blob/main/pack/digital-platform/08-service-clauses/DP.SC.112-subscription-billing.md) — how the platform handles cancellation, including a 7-day grace period.

