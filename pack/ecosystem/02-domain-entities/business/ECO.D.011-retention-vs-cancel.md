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

These two signals describe different aspects of a payer's status in a subscription model. Confusing them produces inaccurate churn metrics and leads to misinterpretation of user behavior.

| Class | Nature of the signal | Source | Payer action |
|-------|----------------------|--------|--------------|
| **Retention signal** | Activity or a renewal payment during the period | Bot, platform, billing system | No explicit action is required. Automatic renewal or ordinary use is enough. |
| **Cancel** | Explicit end to the subscription relationship | The "Unsubscribe" button, a bank reversing a transaction, or the `/cancel` command sent to the chatbot | Requires an explicit action by the payer or by a system, such as a chargeback. |

A **retention signal** is a derived indicator that a person remains in the system. It draws on:
- whether the most recent bot or app session occurred within the past N days,
- how much the person uses the product (views, actions, `slot_logged`),
- whether a renewal payment occurs in the current billing cycle.

**Cancel** is an atomic event that marks the end of the relationship. It has a timestamp and a reason (user-initiated, payment-failed, fraud, gdpr-erasure, etc.).

## Distinction tests

1. **"Can a user count as retained without taking explicit action?"** Yes. Automatic subscription renewal and occasional visits still count as retention.
2. **"Can a subscription end without a pre-cancel signal?"** Yes. This is silent churn. It can happen when a bank revokes a card, a subscription expires without automatic renewal, or the billing system fails.
3. **"Can you reconstruct retention from logs after the fact?"** Yes. Retention is a metric derived from `activity_log`. Cancel is a timestamped event that you cannot infer from activity.

## GDPR note

> The platform stores retention data according to the PII boundaries in [DP.SC.121](https://github.com/aisystant/PACK-digital-platform/blob/main/pack/digital-platform/08-service-clauses/DP.SC.121-ontology-grounded-answers.md).
>
> When the platform processes a `right-to-be-forgotten` request (B-004 in the Backlog), **it deletes the data subject's retention history along with their PII**. This includes `activity_log` events, payment history linked to `ory_id`, and any derived per-user aggregates.
>
> The platform keeps **cohort-level** caches and derived metrics (W{N} cohort retention aggregates and MRR/ARR by segment without user links) only in anonymized form, so no one can reconstruct the data subject's identity.
>
> For Cancel events with the reason `gdpr-erasure`, the platform records enough metadata to audit the deletion but does not include PII.

## Related concepts (do not confuse)

- **Churn** = the proportion of a cohort with a Cancel event during a given period. It is a metric, not a signal.
- **Inactive** ≠ Cancel. Inactive means there is no retention signal and no explicit Cancel event. A rule can classify an inactive subscription as churn (for example, a forced downgrade after 90 days of inactivity).
- **Pause / Suspend** means putting the subscription on hold. It is not Cancel because the relationship continues. It is not retention because billing stops temporarily. It is a separate class.

## Applicability

Use this distinction when:
- designing MRR, ARR, and churn metrics (deciding what to include or exclude),
- configuring retention notifications (using retention signals only, not Cancel events),
- handling GDPR requests (deciding what to delete and what to anonymize),
- reporting silent churn and voluntary churn separately to the pilot.

## Related entries

- [ECO.D.010](ECO.D.010-payment-models.md) — subscription ≠ purchase ≠ donation. Retention and Cancel apply to subscriptions.
- [ECO.D.012](ECO.D.012-money-vs-balances.md) — transaction for consideration ≠ balance tracking.
- [DP.SC.121](https://github.com/aisystant/PACK-digital-platform/blob/main/pack/digital-platform/08-service-clauses/DP.SC.121-ontology-grounded-answers.md) — PII boundaries.
- [DP.SC.112](https://github.com/aisystant/PACK-digital-platform/blob/main/pack/digital-platform/08-service-clauses/DP.SC.112-subscription-billing.md) — platform cancellation flow (7-day grace period).

