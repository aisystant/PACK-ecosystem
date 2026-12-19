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
|----------|---------------------|--------------------|
| **Nature of the fact** | Constitutive — recording it establishes the fact | Derived — the system computes it from historical data |
| **Expiry** | Never expires; once it happens, it remains true | Expires or refreshes each period (week, month) |
| **Writer** | Has a writer — a specific action records it at a specific time | May have no dedicated writer — the system computes it |
| **Follows the principle "N+1 is impossible without N"** | Yes — progress accumulates | Not always — an expiring status can roll back progress |

## Antipattern

A proposed design treats a participant checklist fact ("selected a personal project", "recorded the first Work Product of the week") like a Periodic Aggregate of activity ("Work Product of the week", a status that refreshes or expires for the current week). These are different kinds of facts. A Periodic Aggregate derives from historical data and has no dedicated writer. A participant checklist fact has a writer and a specific time of recording.

## Rule

Model a checklist fact as a Monotonic Milestone (read with `EXISTS`, no expiry) if removing it after a period of inactivity would roll back progress and violate the principle "N+1 is impossible without N" (you cannot confirm the second stage without confirming the first). If regularity or frequency matters, track it as a SEPARATE counter rather than combining it with the Monotonic Milestone. Technical fields such as `period_id` in the event payload can make writes idempotent, but they do not change how readers interpret the fact.

## Distinction Test

"If the participant does nothing for a period, should the fact disappear?" No → Milestone (monotonic, constitutive). Yes → Aggregate or counter (derived, expires).

## Applicability

Use this Distinction when designing participant facts for ecosystem checklists or progress maps and deciding whether a fact persists indefinitely or refreshes each period. It applies especially to the engagement pipeline: project selection, the first Work Product, and later milestones along the track.

## Related Items

- Sources: participant checklist fact semantics, the S1/S2 Workshop plan, and the guide pipeline.
- Related Distinctions (verified, not duplicates): `DP.D.004` (Indicator ≠ Fact) and `DP.D.005` (Input Indicator ≠ Derived Indicator) in PACK-digital-platform. Both apply at the Platform level. This Distinction covers the specific case of participant facts in the ecosystem domain.
- At the time of Verification, PACK-digital-platform does not define the event schemas `project_selected.v1` / `weekly_work_product_set.v1` as separate Pack entities.

