---
consumer: Alyona (Promotion Lead), Lead (moves through the funnel)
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
summary: Orchestrates the journey from Lead to Buyer or Community Member, from lead
  generation through retention (levels 0–2 of the token-level implementation). The
  Organizational Development Manager creates the funnel, and the Operations Manager
  runs it.
type: pipe
valid_from: 2026-07-10
---

# [ECO.PIPE.001] Promotion Funnel

> **Status: draft.** Funnels form the third orchestration layer, after Systems and Methods. This funnel is the third of five Systems in Alyona's report.

## Owner

The Organizational Development Manager creates the funnel. The Operations Manager (Alyona, `DP.ROLE.082`) then runs it.

## What It Orchestrates

The sequence of Methods applied to Systems:

```
ECO.SYS.001 (Lead, state 1: cold)
  → [optional: ECO.M.024 communication quality check]
  → ECO.SYS.001 (state 2: completes first contact or assessment)
  → [optional: ECO.M.024]
  → ECO.M.022 (transition to the "Buyer" boundary state)
  → ECO.M.023 (transition to ECO.SYS.002/003, state 1: Basic Member)
```

## Boundary

**In scope:** The full journey from lead generation through retention. This corresponds to levels 0–2 of the token-level implementation (Navigator Bot + Diagnostician → Systematicity Marathon → Composure Workshop).

**Out of scope:**
- Work with the active core of the Community (Mentor → Master, visibility). This belongs to `ECO.PIPE.002`.
- Club quality screening through an alternative channel (the Introductory Suit Case Review, level 4a). The original five Systems **do not cover it**. It remains a candidate Method or operating mode for this funnel.

## Invariants

The funnel inherits invariant `ECO.SC.003`: every Lead that enters the funnel has a traceable state and receives at least one attempt to move it to the next state during the funnel cycle.

## Related Initiatives

- Marketing generates Leads that enter the funnel.
- The subscription implements `ECO.M.022` (the Lead-to-Buyer transition).
- The Personal Development Program with Mentors provides the first token-level implementation, covering levels 0–2.

## Scenarios

1. **The Systematicity Marathon implements `ECO.M.022`.** Level 1 is the first paid Step in the funnel.
2. **The Composure Workshop creates a small community as a side effect of its group format.** At level 2, the funnel continues: the purchase triggers `ECO.M.023`, and the community (`ECO.SYS.002`) grows without a separate recruitment Step.

