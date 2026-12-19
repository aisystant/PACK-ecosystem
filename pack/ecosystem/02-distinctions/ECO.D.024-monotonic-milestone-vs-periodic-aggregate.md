---
created: 2026-09-13
epistemic_stage: observed
id: ECO.D.024
name: '"At least once" monotonic milestone ≠ Periodic aggregate'
trust: draft
type: distinction
---

# ECO.D.024: Monotonic milestone ≠ Periodic aggregate

## Distinction

| Parameter | Monotonic milestone | Periodic aggregate |
|----------|------------------|------------------------|
| **Nature of the fact** | Constitutive: recording the fact establishes it | Derived: the system derives it from historical data |
| **Expiration** | Never expires; once it happens, it remains true | Expires or refreshes each period (week, month) |
| **Writer** | Has a writer: a specific action records the fact at a specific time | May have no writer: the system computes it |
| **Compliance with the principle "N+1 is impossible without N"** | Complies: the progress map accumulates milestones | May violate it: an expiring status can make progress go backward |

## Antipattern

Model a participant checklist fact ("personal project selected" or "first Work Product of the week recorded") like a periodic activity metric ("Work Product of the week," a current-week status that refreshes or expires). The analogy confuses two categories. The periodic aggregate has no writer of its own and derives from past activity. The checklist fact has a writer and a specific time when the writer records it.

## Rule

Model a checklist fact as a monotonic milestone (read with `EXISTS`, no expiration) if removing it after a period of participant inactivity would reverse progress and violate the principle "N+1 is impossible without N." For example, you cannot confirm the second stage without confirming the first. If regularity matters, track it as a SEPARATE counter fact. Do not mix it with the monotonic milestone. Technical fields such as `period_id` can appear in the event payload to make writes idempotent. They do not change how readers interpret the fact.

## Distinction test

"If the participant does nothing for a full period, should the fact disappear?" No → milestone (monotonic, constitutive). Yes → aggregate or counter (derived, expiring).

## Applicability

Use this distinction when designing participant facts for ecosystem checklists or progress maps. Decide whether the fact persists indefinitely once recorded or refreshes each period. This applies especially to the engagement pipeline: project selection, the first Work Product, and later track milestones.

## Related items

- `DP.D.004` (Indicator ≠ Fact) and `DP.D.005` (Input indicator ≠ Derived indicator) in PACK-digital-platform are general Platform-level Distinctions. This Distinction covers the specific case of participant facts in the ecosystem Domain.
- PACK-digital-platform does not define the `project_selected.v1` and `weekly_work_product_set.v1` event schemas as separate Pack entities.

