---
consumer: Head of promotion; Lead (progresses through the funnel)
id: ECO.PIPE.001
layer: L1-Promotion
name: Promotion Funnel
related:
  realizes:
  - ECO.SC.003
  see_also:
  - ECO.PIPE.002
  uses:
  - ECO.SYS.001
  - ECO.SYS.002
  - ECO.SYS.003
  - ECO.M.022
  - ECO.M.023
  - ECO.M.024
s2r_families:
- F1
status: draft
summary: Orchestrates the path from Lead to Buyer or Community Member, from lead generation
  to retention (levels 0–2 of the token-level implementation). The Organizational
  Development Manager creates the funnel, and the Operations Manager runs it.
type: pipe
valid_from: 2026-07-10
---

# [ECO.PIPE.001] Promotion Funnel

> **Status: draft.** Funnels come after systems and methods. They form the third orchestration layer.

## Owner

The Organizational Development Manager creates the funnel. The Operations Manager (`DP.ROLE.082`) then runs it.

## What it orchestrates

A sequence of methods applied to systems:

```
ECO.SYS.001 (Lead, state 1: cold)
  → [optional: ECO.M.024 communication quality check]
  → ECO.SYS.001 (state 2: completed initial contact or diagnostic assessment)
  → [optional: ECO.M.024]
  → ECO.M.022 (transition to the "Buyer" boundary state)
  → ECO.M.023 (transition to ECO.SYS.002/003, state 1: basic member)
```

## Boundary

**In scope:** The full path from lead generation to retention. This corresponds to levels 0–2 of the token-level implementation (Navigator Bot + Diagnostician → Systematic Practice Marathon → Composure Workshop).

**Out of scope:**
- Work with the Community's active core (progression from Mentor to Master and building recognition). This belongs to `ECO.PIPE.002`.
- Club admission screening through an alternative channel (the Introductory Suit Case Review, level 4a). The original five systems **do not cover this screening**. It may become a method or mode of this funnel, but it is not in the current scope.

## Invariants

The funnel inherits the invariant from `ECO.SC.003`: each Lead who enters the funnel has a traceable state and at least one attempt to advance them per funnel cycle.

## Related activities

- Marketing generates Leads who enter the funnel.
- Subscription functionality implements `ECO.M.022` (the transition from Lead to Buyer).
- The Personal Development Program with Mentors provides the first token-level implementation at levels 0–2.

## Scenarios

1. **The Systematic Practice Marathon implements `ECO.M.022`.** Level 1 is the funnel's first paid step.
2. **The Composure Workshop starts a small Community as a side effect of its group format.** The funnel continues at level 2. Purchases trigger `ECO.M.023`, and the Community (`ECO.SYS.002`) grows without a separate step.

