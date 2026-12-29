---
consumer: Head of Promotion, Lead (passes through the funnel)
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
  to retention. Levels 0–2 of the Personal Development with Mentors Program provide
  a concrete implementation. The organizational development manager creates the funnel,
  and the operations manager runs it.
type: pipe
valid_from: 2026-07-10
---

# [ECO.PIPE.001] Promotion Funnel

> **Status: draft.** Funnels form the third orchestration layer, after systems and methods. The Promotion Funnel is the third of the five ecosystem systems.

## Owner

The organizational development manager creates the funnel. The operations manager (head of promotion, `DP.ROLE.082`) runs it.

## What it orchestrates

The sequence of methods that move participants through system states:

```
ECO.SYS.001 (Lead, state 1: cold)
  → [optional: ECO.M.024 communication quality control]
  → ECO.SYS.001 (state 2: completed initial contact or diagnosis)
  → [optional: ECO.M.024]
  → ECO.M.022 (transition to the boundary state "buyer")
  → ECO.M.023 (transition to ECO.SYS.002/003, state 1: basic member)
```

## Boundary

**In scope:** The full path from lead generation to retention. It corresponds to levels 0–2 of the concrete implementation: Navigator Bot + Diagnostician → Systematicity Marathon → Composure Practicum.

**Out of scope:**
- Work with the active core of the Community, including progression from mentor to master and gaining recognition. This belongs to `ECO.PIPE.002`.
- Screening for club admission through an alternative channel (the Introductory Suit Review at level 4a of the Personal Development with Mentors Program). **The original five systems do not cover this.** It is outside the current scope but could later become a method or mode of this funnel.

## Invariants

The funnel inherits the invariant from `ECO.SC.003`: every Lead who enters the funnel has a traceable state, and each funnel cycle includes at least one attempt to move that Lead to the next state.

## Related work products

- Marketing brings Leads into the funnel.
- The subscription system implements `ECO.M.022`, the transition from Lead to Buyer.
- Levels 0–2 of the Personal Development with Mentors Program provide the first concrete implementation.

## Scenarios

1. **The Systematicity Marathon implements `ECO.M.022`.** Level 1 of the program is the first paid step in the funnel.
2. **The Composure Practicum forms a small Community as a by-product of its group format.** At level 2 of the program, the funnel continues: each purchase triggers `ECO.M.023`, and the Community (`ECO.SYS.002`) grows without a separate recruitment step.

