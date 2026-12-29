---
consumer: Head of promotion, Community Member (moves through the funnel)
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
summary: Helps a Community Member become known, first within the Community and then
  beyond it. Levels 3–4 of the token-level implementation include hot-seat reviews
  in the IWE Workshop.
type: pipe
valid_from: 2026-07-10
---

# [ECO.PIPE.002] Talent Development Funnel

> **Status: draft.**

## Owner

The head of promotion (`DP.ROLE.082`) owns the domain content: the criteria for talent development and the scale for recognition.

## What the funnel orchestrates

The funnel manages individual transitions within `ECO.SYS.003-community-member` through states 2→3→4 (active subscriber → mentor → master). These transitions do not yet have separate `ECO.M.NNN` method descriptions (see `ECO.SYS.003 §Methods`).

```
ECO.SYS.003 (state 1: basic member)
  → [not formalized] active subscriber (state 2)
  → [not formalized] mentor (state 3, hot-seat reviews)
  → [not formalized] master (state 4, recognition beyond the Community)
```

## Boundary

**The funnel covers:** the path from active Community membership to popularity within the Community and recognition beyond it. This corresponds to levels 3–4 of the token-level implementation (Personal AI Practicum → IWE Workshop).

**The funnel does NOT cover:**
- Lead generation and initial acquisition. These belong to `ECO.PIPE.001`.
- The distinction between popularity within the Community and recognition beyond it. `ECO.SYS.003` defines this distinction as a state attribute. The funnel only moves participants between states.

## Invariants

The funnel inherits the `ECO.SC.003` invariant at the participant level: each participant's state remains traceable throughout the talent development cycle.

## Open questions

- The `2→3→4` transitions do not yet have separate `ECO.M.NNN` method descriptions. The available evidence, including level 4 hot-seat reviews in the IWE Workshop, is not enough to formalize them.
- Focused challenges and other themed activities within the IWE Workshop may form secondary funnels. For example, a graduate who creates a focused challenge moves from being recognized to developing talent. This transition falls outside the current scope and may require a new method or system.

## Related tools and programs

- ContentPipeline generates materials for the funnel.
- The Personal Development Program with Mentors provides the token-level implementation at levels 3–4.

## Scenarios

1. **A hot-seat review in the IWE Workshop helps a participant become a mentor.** This is a level 4 activity and corresponds to the `2→3` transition in `ECO.SYS.003`.
2. **Graduating from the Personal AI Practicum gives participants an initial, recognizable identity: Iron Human.** This happens at level 3, before they formally join the IWE Workshop.

