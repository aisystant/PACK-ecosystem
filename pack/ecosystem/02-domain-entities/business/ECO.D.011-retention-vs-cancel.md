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

These are two types of signals about a payer's status in a subscription model. Mixing them up produces misleading churn metrics and leads to misreading user behavior.

| Class | Nature of the signal | Source | Action by the payer |
|-------|----------------------|--------|---------------------|
| **Retention signal** | Activity (or a renewal payment) during a period | Bot, Platform, billing system | NO explicit action required: automatic renewal or ordinary use is enough |
| **Cancel** | An explicit end to the subscription relationship | The "Unsubscribe" button, a bank reversing a transaction, or the `/cancel` command sent to the chatbot | Requires an explicit action by the payer or the system (for example, a chargeback) |

**Retention signal** is a derived indicator: "The person remains in the system." It draws on:
- a bot or app session within the last N days,
- product usage (views, actions, slot_logged),
- a renewal payment in the current billing cycle.

**Cancel** is an atomic event: "The subscription relationship ends." It has a timestamp and a reason (user-initiated, payment-failed, fraud, gdpr-erasure, and so on).

## Distinction tests

1. **"Can a user count as retained without taking an explicit action?"** Yes. A subscription that renews automatically still counts as retention even if the user rarely visits.
2. **"Can a user's subscription end without a pre-cancel signal?"** Yes. This is silent churn: the bank revokes the card, the subscription expires without renewal because automatic renewal is off, or the billing system fails.
3. **"Can you reconstruct retention from logs after the fact?"** Yes. Retention is a metric derived from activity_log. Cancel is a timestamped event. You cannot infer it from activity.

## GDPR note

> Store retention data according to [DP.SC.121](https://github.com/aisystant/PACK-digital-platform/blob/main/pack/digital-platform/08-service-clauses/DP.SC.121-ontology-grounded-answers.md) (PII boundaries).
>
> When processing a `right-to-be-forgotten` request (B-004 in the Backlog), **delete the data subject's retention history along with their PII**. This includes `activity_log` events, payment history linked to ory_id, and any per-user Derived Aggregates.
>
> Keep **cohort-level** caches and derived metrics (W{N}-cohort retention aggregates and MRR/ARR by segment with no links to individual users) only in anonymized form, so no one can reidentify the data subject.
>
> Record Cancel events with the reason `gdpr-erasure`. Include enough metadata to audit the deletion, but do not include PII.

## Related terms (do not confuse)

- **Churn** = the share of the cohort with Cancel events during a period. It is a metric, not a signal.
- **Inactive** ≠ Cancel. Inactive means there is no Retention signal but also no explicit Cancel event. A rule can make inactivity count as churn (for example, 90 days of inactivity → mandatory downgrade).
- **Pause / Suspend** — a temporary halt to the subscription. It is not Cancel because the relationship remains in place. It is not retention because billing stops. It is a separate class.

## Applicability

Use this Distinction when:
- designing MRR, ARR, and churn metrics (deciding what to count and what to exclude),
- configuring retention notifications (trigger them only on Retention signals, not on Cancel events),
- processing GDPR requests (deciding what to delete and what to anonymize),
- separating silent churn from voluntary churn in reports for the pilot.

## Related references

- [ECO.D.010](ECO.D.010-payment-models.md) — subscription ≠ purchase ≠ donation. Retention and Cancel apply to subscriptions.
- [ECO.D.012](ECO.D.012-money-vs-balances.md) — a transaction for consideration ≠ balance tracking.
- [DP.SC.121](https://github.com/aisystant/PACK-digital-platform/blob/main/pack/digital-platform/08-service-clauses/DP.SC.121-ontology-grounded-answers.md) — PII boundaries.
- [DP.SC.112](https://github.com/aisystant/PACK-digital-platform/blob/main/pack/digital-platform/08-service-clauses/DP.SC.112-subscription-billing.md) — the Platform's cancellation flow (7-day grace period).

