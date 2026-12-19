---
created: 2026-09-13
epistemic_stage: observed
id: ECO.D.024
name: Monotonic Milestone ("At Least Once") ≠ Periodic Aggregate
trust: draft
type: distinction
---

# ECO.D.024: Monotonic Milestone ≠ Periodic Aggregate

## Distinction

| Parameter | Monotonic Milestone | Periodic Aggregate |
|----------|------------------|------------------------|
| **Nature of the fact** | Constitutive — the act of recording it establishes the fact | Derived — the system computes it from past activity |
| **Expiration** | Never expires; once achieved, it stays achieved | Expires or refreshes each period (week, month) |
| **Writer** | A specific action records the fact at a specific time | May have no dedicated writer; the system computes it |
| **Adherence to the principle "N+1 is impossible without N"** | Adheres — the progress map is cumulative | May violate the principle — an expiring status can roll back progress |

## Antipattern

Modeling a participant checklist fact ("personal project selected," "first Work Product of the week recorded") as if it were a periodic activity metric, such as "product of the week," whose status refreshes or expires with the current week. The analogy conflates two categories: a periodic aggregate has no writer of its own and derives from past activity, while a participant checklist fact has a writer and a specific time of recording.

## Rule

Model a checklist fact as a monotonic milestone (read with `EXISTS`, no expiration) if removing it after a period of inactivity would roll back progress and violate the principle "N+1 is impossible without N" (you cannot confirm the second stage before confirming the first). If regularity or frequency matters, track it as a SEPARATE counter fact. Do not combine it with the monotonic milestone. Technical fields such as `period_id` in the event payload can make writes idempotent, but they do not change what it means to read the fact.

## Distinction Test

"If the participant does nothing for one period, should the fact disappear?" No → milestone (monotonic, constitutive). Yes → aggregate or counter (derived, expires).

## Applicability

Use this distinction when designing participant facts for ecosystem checklists or progress maps that need to distinguish facts that accumulate indefinitely from facts that refresh each period. It applies especially to the engagement pipeline: project selection, the first Work Product, and later milestones on the track.

## Related
- Related but not duplicates: `DP.D.004` (Indicator ≠ Fact) and `DP.D.005` (Input Indicator ≠ Derived Indicator) in PACK-digital-platform. Both are general Platform-level distinctions. This distinction applies specifically to participant facts in the ecosystem Domain.
- As of the review, PACK-digital-platform does not define the `project_selected.v1` and `weekly_work_product_set.v1` event schemas as separate Pack entities.

