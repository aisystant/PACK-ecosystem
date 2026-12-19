---
created: 2026-09-13
epistemic_stage: observed
id: ECO.D.024
name: Monotonic “at least once” milestone ≠ Periodic aggregate
trust: draft
type: distinction
---

# ECO.D.024: Monotonic milestone ≠ Periodic aggregate

## Distinction

| Parameter | Monotonic milestone | Periodic aggregate |
|----------|----------------------|--------------------|
| **Nature of the fact** | Constitutive — the act of recording establishes the fact | Derived — the system computes it from historical data |
| **Expiration** | Never expires; once it happens, it remains true | Expires or refreshes each period (week or month) |
| **Writer** | A specific action establishes the fact at a specific time | May have no dedicated writer; the system computes it |
| **Follows the principle “N+1 is impossible without N”** | Yes — the progress map accumulates milestones | Not always — an expiring status can roll back progress |

## Antipattern

Modeling a participant checklist fact (“the participant selects a personal project” or “the participant records the first Work Product of the week”) like a periodic activity metric (“Work Product of the week,” a status that refreshes or expires each week). These are different categories of facts. A periodic aggregate has no writer of its own and derives from historical data. A checklist fact has a writer and a specific time of recording.

## Rule

Model a checklist fact as a monotonic milestone if removing it after a period of inactivity would roll back progress and violate the principle “N+1 is impossible without N.” You cannot confirm the second stage without confirming the first. The reader checks the fact with `EXISTS`, and the fact does not expire. If regularity matters, track it with a SEPARATE counter. Do not combine it with the monotonic milestone. Technical fields such as `period_id` in the event payload can make writes idempotent, but they do not change how the reader interprets the fact.

## Distinction test

“If the participant does nothing for one period, should the fact disappear?” No → milestone (monotonic, constitutive). Yes → aggregate or counter (derived, expiring).

## Applicability

Use this Distinction when designing participant checklists or progress maps for the ecosystem and deciding whether a fact persists indefinitely or refreshes each period. It applies especially to the engagement pipeline: project selection, the first Work Product, and later milestones along the track.

## Related items

- `DP.D.004` (Indicator ≠ Fact) and `DP.D.005` (Input indicator ≠ Derived indicator) in PACK-digital-platform describe general Platform-level Distinctions. This Distinction covers the specific case of participant facts in the ecosystem Domain.
- At the time of review, PACK-digital-platform did not define the event schemas `project_selected.v1` and `weekly_work_product_set.v1` as separate Pack entities.

