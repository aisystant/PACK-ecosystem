---
consumer: Head of promotion; Community Member (moves through the funnel)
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
summary: Helps a Community Member gain recognition within the Community and become
  known beyond it, through hot-seat Case Reviews in the IWE Workshop.
type: pipe
valid_from: 2026-07-10
---

# [ECO.PIPE.002] Talent Development Funnel

> **Status: draft.**

## Owner

The head of promotion (`DP.ROLE.082`) owns the talent development criteria and the scale for measuring recognition.

## What it orchestrates

The funnel manages individual transitions between states 2→3→4 in `ECO.SYS.003-community-member`: active subscriber → Mentor → Master. These transitions do not yet have separate `ECO.M.NNN` entries (see `ECO.SYS.003 §Methods`). The IWE Workshop's hot-seat Case Reviews inform this sequence.

```
ECO.SYS.003 (state 1: basic member)
  → [not yet formalized] active subscriber (state 2)
  → [not yet formalized] Mentor (state 3, hot-seat Case Reviews)
  → [not yet formalized] Master (state 4, recognition beyond the Community)
```

## Boundary

**In scope:** The path from active Community Member to recognition within and beyond the Community. It spans levels 3–4, from the Personal AI Workshop to the IWE Workshop.

**Out of scope:**
- Lead generation and initial acquisition belong to `ECO.PIPE.001`.
- The Distinction between popularity within the Community and recognition beyond it is a state attribute of `ECO.SYS.003`. The funnel only manages transitions between those states.

## Invariants

The funnel inherits the `ECO.SC.003` invariant at the participant level: each participant's state remains traceable throughout the talent development cycle.

## Open questions

- The `2→3→4` transitions do not yet have separate `ECO.M.NNN` entries. Evidence remains limited beyond level 4, where the IWE Workshop uses hot-seat Case Reviews.
- Short marathons and themed activities within the IWE Workshop may form secondary funnels. For example, a graduate who creates a short marathon moves from recognized participant to producer. This transition is outside the current scope and may need a separate Method or System.

## Related tools and programs

- ContentPipeline generates materials for the funnel.
- The Personal Development Program with Mentors puts levels 3–4 into practice.

## Scenarios

1. **A hot-seat Case Review in the IWE Workshop helps a participant become a Mentor.** This is the `2→3` transition in `ECO.SYS.003`.
2. **Graduates of the Personal AI Workshop gain a recognizable identity as an Iron Human.** At level 3, this is an early sign of recognition, even before they formally join the IWE Workshop.

