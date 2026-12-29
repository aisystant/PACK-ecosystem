---
consumer: Head of Promotion, Talent Development Funnel (ECO.PIPE.002)
id: ECO.SYS.003
layer: L1-Promotion
name: Community Member
related:
  realizes:
  - ECO.SC.003
  see_also:
  - ECO.SYS.002
  - ECO.SYS.001
  - ECO.PIPE.002
  uses: []
s2r_families:
- F1
status: draft
summary: An individual member of the Community whose trajectory from mentor to master
  brings greater popularity and recognition. Each member is a system with its own
  lifecycle within ECO.SYS.002.
type: sys
valid_from: 2026-07-10
---

# [ECO.SYS.003] Community Member

> **Status: draft.**

## Owner

The Head of Promotion (`DP.ROLE.082`) owns the domain content, including the criteria for moving from mentor to master and the popularity scale. Structural changes go only through the R5 Architect.

## Instance level

`instance_level: yes` — each Community Member has a database record with a member profile and a membership timeline.

## States

| # | State | Description | Characteristic |
|---|-----------|----------|-----------------|
| 1 | **basic member** | Has just completed `ECO.M.023-buyer-to-member`; membership is passive | popularity/recognition = 0 |
| 2 | **active subscriber** | The IWE Workshop subscription model records when the member joins and when they last pay | popularity grows within the Community |
| 3 | **mentor** | Guides other members through hot-seat reviews and one-on-one sessions | popularity is high within the Community |
| 4 | **master** | Has trained mentors or launched a product of their own, such as a mini-marathon | recognition extends beyond the Community (see the distinction below) |

**Distinction: popularity ≠ recognition.** Popularity is a characteristic within the Community (states 2–3). Recognition is a characteristic beyond the Community (state 4, covered by the Talent Development Funnel, `ECO.PIPE.002`). Neither characteristic decreases as the member advances through `1→2→3→4`. They use different scales, which remain to be defined.

## Boundary

**The system includes:** anyone who completes `ECO.M.023-buyer-to-member`, from a passive member to a master recognized beyond the Community.

**The system does NOT include:**
- A Lead (`ECO.SYS.001`) who has not made the transition.
- The Community as a collective entity (`ECO.SYS.002`). A Community Member is part of the Community, not the other way around.
- Club admission screening, such as an introductory suit review that offers an alternative route into the IWE Workshop outside the main funnel. This is a mode of the Promotion Funnel (`ECO.PIPE.001`), not a member state. It is a candidate for addition to that funnel.

## Boundary states

There are no exit states that require a separate system. A master (state 4) remains a Community Member even after gaining recognition beyond the Community. This system defines no exit, unlike Lead, which has an explicit buyer exit state.

## Invariants

1. The `mentor → master` transition (3→4) depends on a concrete result, not on time spent as a mentor. The member must train a mentor or launch a product of their own. This follows the gate-driven advancement principle in `ECO.M.021-educational-funnel-by-mastery-stages` §3.
2. Popularity within the Community cannot decline faster than the recorded drop in activity. A numerical rule remains to be defined.
3. Tracking of external recognition starts at state 4. Before then, the attribute remains unset: it is not applicable, not zero.

## Methods

| Method | Transition | File |
|-------|---------|------|
| `ECO.M.023-buyer-to-member` | Buyer (boundary state of `ECO.SYS.001`) → 1 (basic member) | `03-methods/ECO.M.023-buyer-to-member.md` |

The `1→2→3→4` transitions (member → mentor → master) do not yet have separate `ECO.M.NNN` methods. Evidence from the IWE Workshop covers state 4, but there is not enough evidence to define the methods for all transitions. The IWE Workshop's hot-seat practice can inform that work.

## Related systems

- `ECO.SYS.002-community.md` — the supersystem. The Community Member is an element of the aggregate.
- `ECO.SYS.001-lead.md` — the preceding status.
- `ECO.PIPE.002-production-pipeline.md` — the Talent Development Funnel coordinates the `2→3→4` transitions.

## Scenarios

1. **A graduate of the Personal AI Practicum gets an IWE Workshop subscription for 1–3 months.** The subscription is meant to trigger an automatic transition from buyer to state 1 (basic member). The transition rules still need clarification.
2. **An IWE Workshop member becomes a mentor through a hot-seat review.** The member moves from state 2 to state 3 and enters the Talent Development Funnel.
3. **An IWE Workshop graduate creates a mini-marathon.** The member moves from state 3 to state 4. This is an example of a secondary funnel within the IWE Workshop and a candidate for a new method or system.

