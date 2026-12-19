---
consumer: Alyona (Promotion Lead), Community Member (goes through the funnel)
id: ECO.PIPE.002
layer: L1-Promotion
name: Production Funnel
related:
  realizes:
  - ECO.SC.003
  see_also:
  - ECO.PIPE.001
  uses:
  - ECO.SYS.002
  - ECO.SYS.003
s2r_families:
- F1
status: draft
summary: Takes participants from community membership to wider recognition through
  hot-seat Case Reviews in the Community of Engineer-Managers.
type: pipe
valid_from: 2026-07-10
---

# [ECO.PIPE.002] Production Funnel

> **Status: draft.** Source: Alyona's talk, system 5 of 5.

## Owner

Alyona Chaikovskaya (`DP.ROLE.082`) owns the domain content: production criteria and the recognition scale.

## What it orchestrates

The funnel guides individual transitions through states 2→3→4 in `ECO.SYS.003-community-member`: active subscriber → Mentor → Master. These transitions do not yet have separate `ECO.M.NNN` entries. See `ECO.SYS.003 §Methods` for the proposed methods, which draw on hot-seat Case Reviews in the Community of Engineer-Managers.

```
ECO.SYS.003 (state 1: basic member)
  → [not formalized] active subscriber (state 2)
  → [not formalized] Mentor (state 3, hot-seat Case Reviews)
  → [not formalized] Master (state 4, recognition beyond the community)
```

## Boundary

**In scope:** The path from active community membership to popularity and wider recognition. It corresponds to levels 3–4 of the token-level implementation, from the Personal AI Workshop to the Iron Man Workshop.

**Out of scope:**
- Lead generation and initial acquisition belong to `ECO.PIPE.001`.
- The Distinction between popularity within the community and recognition beyond it belongs to `ECO.SYS.003` as a state attribute. The funnel only moves participants between these states.

## Invariants

The funnel inherits the participant-level invariant from `ECO.SC.003`: each participant's state remains traceable throughout the production cycle.

## Open questions

- The `2→3→4` transition methods do not yet have separate `ECO.M.NNN` entries. There is not enough empirical evidence beyond the level 4 implementation. Hot-seat Case Reviews in the Community of Engineer-Managers are the basis for the proposed methods.
- Smaller Marathons and themed activities within the Community of Engineer-Managers may form internal secondary funnels. A graduate who creates a smaller Marathon moves from recognised participant to producer. This transition falls outside the current scope and may need a new Method or System.

## Related tools and programs

- ContentPipeline generates materials for the funnel.
- The Personal Development Program with Mentors provides the token-level implementation for levels 3–4.

## Scenarios

1. **A hot-seat Case Review in the Community of Engineer-Managers helps a participant become a Mentor.** This is the `2→3` transition in `ECO.SYS.003`, at implementation level 4.
2. **Graduating from the Personal AI Workshop gives participants a recognisable label: "Iron Man".** This is an early sign of the funnel at implementation level 3, before participants formally join the Community of Engineer-Managers.

