---
consumer: The head of promotion and the Community Member who progresses through the
  funnel.
id: ECO.PIPE.002
layer: L1-Promotion
name: Talent Development Funnel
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
summary: Helps a Community Member gain recognition inside and outside the Community
  through hot-seat Case Reviews in the IWE Workshop.
type: pipe
valid_from: 2026-07-10
---

# [ECO.PIPE.002] Talent Development Funnel

> **Status: draft.**

## Owner

The head of promotion (`DP.ROLE.082`) owns the domain content, including the talent development criteria and the recognition scale.

## What the funnel coordinates

The funnel moves individual Community Members (`ECO.SYS.003-community-member`) through states 2→3→4: active subscriber → Mentor → Master. These transitions do not yet have separate `ECO.M.NNN` entries. See `ECO.SYS.003 §Methods`.

```
ECO.SYS.003 (state 1: basic member)
  → [not formalized] active subscriber (state 2)
  → [not formalized] Mentor (state 3, hot-seat Case Reviews)
  → [not formalized] Master (state 4, recognition outside the Community)
```

## Boundary

**In scope:** The path from active Community Member to recognition inside or outside the Community, from the Personal AI Practicum to the IWE Workshop.

**Out of scope:**
- Lead generation and initial acquisition belong to `ECO.PIPE.001`.
- The Distinction between popularity within the Community and recognition outside it belongs to `ECO.SYS.003` as a state attribute. The funnel only moves members between states.

## Invariants

The funnel inherits the `ECO.SC.003` invariant at the participant level: each participant's state remains traceable throughout the funnel.

## Open questions

- The `2→3→4` transitions do not yet have separate `ECO.M.NNN` entries. Evidence is limited to hot-seat Case Reviews in the IWE Workshop.
- Shorter Marathons and themed activities within the IWE Workshop may form secondary funnels. For example, a graduate who creates a shorter Marathon moves from recognized member to producer. This transition is outside the current scope and may warrant a separate Method or System.

## Supporting tool

- ContentPipeline generates talent development materials.

## Scenarios

1. **A hot-seat Case Review in the IWE Workshop helps a participant become a Mentor.** This is the `2→3` transition in `ECO.SYS.003`.
2. **A Personal AI Practicum graduate takes on the Iron Human identity.** This gives the graduate a recognizable identity before they formally join the IWE Workshop.

