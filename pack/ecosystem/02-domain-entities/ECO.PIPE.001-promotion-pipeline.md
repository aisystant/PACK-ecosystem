---
consumer: Head of promotion; Lead (moves through the funnel)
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
summary: Orchestrates the Lead's path to becoming a Buyer or Community Member, from
  lead generation to retention. The Organizational Development Manager creates the
  funnel, and the operations manager manages it.
type: pipe
valid_from: 2026-07-10
---

# [ECO.PIPE.001] Promotion Funnel

> **Status: draft.** Funnels form the third layer of orchestration. They come after Systems and Methods.

## Owner

The Organizational Development Manager creates the funnel. The operations manager (`DP.ROLE.082`) manages it.

## What it orchestrates

A sequence of Methods applied to Systems:

```
ECO.SYS.001 (Lead, state 1: cold)
  → [optional: ECO.M.024 communication quality check]
  → ECO.SYS.001 (state 2: completed initial contact or assessment)
  → [optional: ECO.M.024]
  → ECO.M.022 (transition to the "Buyer" boundary state)
  → ECO.M.023 (transition to ECO.SYS.002/003, state 1: basic member)
```

## Boundary

**The funnel covers:** the full path from lead generation to retention (Navigator Bot + Diagnostician → Systematic Practice Marathon → Composure Practicum).

**The funnel does not cover:**
- Work with the Community's active core (progression from Mentor to Master and gaining recognition). This belongs to `ECO.PIPE.002`.
- Screening for club membership through an alternative channel (the “Introductory Costume Review”). The original five Systems do not cover this activity. It may become a Method or operating mode of this funnel.

## Invariants

The funnel inherits the invariant from `ECO.SC.003`: every Lead who enters the funnel has a traceable state, and the funnel makes at least one attempt per cycle to move that Lead to the next state.

## Related processes and programs

- Marketing generates Leads who enter the funnel.
- The subscription process implements `ECO.M.022` (the transition from Lead to Buyer).
- The Personal Development Program with Mentors is the first concrete implementation of this part of the funnel.

## Scenarios

1. **The Systematic Practice Marathon implements `ECO.M.022`.** The Marathon is the first paid step in the funnel.
2. **The Composure Practicum creates a small Community as a by-product of its group format.** The funnel continues: `ECO.M.023` runs when a Lead buys the Practicum, and the Community (`ECO.SYS.002`) grows without a separate recruitment step.

