---
created: 2026-09-13
epistemic_stage: observed
id: ECO.D.024
name: “At least once” monotonic milestone ≠ Periodic aggregate
trust: draft
type: distinction
---

# ECO.D.024: Monotonic milestone ≠ Periodic aggregate

## Distinction

| Parameter | Monotonic milestone | Periodic aggregate |
|----------|------------------|------------------------|
| **Nature of the fact** | Constitutive: recording the fact establishes it | Derived: the System computes it from historical data |
| **Expiration** | Never expires. Once it happens, it stays true. | Expires or refreshes each period (week or month) |
| **Writer** | A specific action records it at a specific time | May have no dedicated writer: the System computes it |
| **Follows the principle “N+1 is impossible without N”** | Yes: the progress map accumulates milestones | Not always: an expired status can make progress appear to go backward |

## Antipattern

Treating a participant checklist fact (“chose a personal project” or “recorded the first Work Product of the week”) as a periodic activity metric, such as a “Work Product of the week” status that refreshes or expires each week. These facts belong to different categories. A periodic aggregate derives from historical data and has no dedicated writer. A checklist fact has a writer and a specific time when the writer records it.

## Rule

Model a checklist fact as a monotonic milestone if removing it after a period of inactivity would undo progress and violate the principle “N+1 is impossible without N.” For example, you cannot confirm the second Mastery stage without confirming the first. Use `EXISTS` to read the fact and do not expire it. If frequency or regularity matters, track it in a SEPARATE counter rather than combining it with the milestone. Technical fields such as `period_id` in the event payload can make writes idempotent, but they do not change how readers interpret the fact.

## Distinction test

“Should the fact disappear if the participant does nothing for a period?” No → milestone (monotonic, constitutive). Yes → aggregate or counter (derived, expires).

## Applicability

Use this distinction when deciding whether participant facts in ecosystem checklists or progress maps should accumulate indefinitely or refresh each period. It applies especially to the engagement pipeline: choosing a project, recording the first Work Product, and reaching later milestones.

## Related entities

- Related but distinct: `DP.D.004` (Indicator ≠ Fact) and `DP.D.005` (Input indicator ≠ Derived indicator) in PACK-digital-platform. Both are general platform-level distinctions. This one applies specifically to Domain facts about ecosystem participants.
- At the time of review, PACK-digital-platform did not define the event schemas `project_selected.v1` and `weekly_work_product_set.v1` as separate Pack entities.

