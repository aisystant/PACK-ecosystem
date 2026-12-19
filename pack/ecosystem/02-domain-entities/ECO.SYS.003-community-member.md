---
consumer: Head of promotion, Talent Development Funnel (ECO.PIPE.002)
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
summary: An individual member of the Community who progresses from Mentor to Master
  and gains popularity and recognition. Each member is a system with its own lifecycle
  within ECO.SYS.002.
type: sys
valid_from: 2026-07-10
---

# [ECO.SYS.003] Community Member

> **Status: draft.**

## Owner

The head of promotion (`DP.ROLE.082`) owns the domain content, including the criteria for progressing from Mentor to Master and the popularity scale. Only the R5 Architect can change the structure.

## Instance level

`instance_level: yes` — The database stores one instance for each Community Member, with a member profile and a membership timeline.

## States

| # | State | Description | Characteristic |
|---|-------|-------------|----------------|
| 1 | **Basic member** | Has just completed `ECO.M.023-buyer-to-member` and holds passive membership | Popularity/recognition = 0 |
| 2 | **Active subscriber** | The IWE Workshop subscription model tracks when the member joins and when they last pay | Popularity grows within the Community |
| 3 | **Mentor** | Guides other participants through hot-seat Case Reviews and one-on-one sessions | High popularity within the Community |
| 4 | **Master** | Has trained Mentors or launched a product of their own, such as a spin-off Marathon | Recognition extends beyond the Community (see Distinction below) |

**Distinction: popularity ≠ recognition.** Popularity measures standing within the Community (states 2–3). Recognition measures visibility outside the Community (state 4, Talent Development Funnel, `ECO.PIPE.002`). Both increase monotonically across `1→2→3→4`, but they use different scales. The metrics for these scales still need to be defined.

## Boundary

**In scope:** Anyone who completes `ECO.M.023-buyer-to-member`, from a passive member to a Master with recognition beyond the Community.

**Out of scope:**
- A Lead (`ECO.SYS.001`) who has not completed the transition.
- The Community as a collective entity (`ECO.SYS.002`). A Community Member is part of the Community, not the other way around.
- Club admission screening. For example, an entry Case Review of a suit offers an alternative route into the IWE Workshop outside the main funnel. It is a candidate route for the Promotion Funnel (`ECO.PIPE.001`), not a Community Member state.

## Boundary states

No exit state requires a separate system. A Master (state 4) remains a Community Member even after gaining recognition outside the Community. The system defines no exit. In contrast, the Lead system has an explicit exit state: buyer.

## Invariants

1. The `Mentor → Master` transition (3→4) requires a concrete outcome: training a Mentor or launching a product. Time spent as a Mentor is not enough. This follows the gate-driven progression principle in `ECO.M.021-educational-funnel-by-mastery-stages` §3.
2. Internal popularity cannot fall faster than the recorded decline in activity. This rule has no numerical definition yet.
3. The system tracks external recognition only from state 4 onward. Before then, the attribute is not applicable and stays unset rather than defaulting to zero.

## Methods

| Method | Transition | File |
|--------|------------|------|
| `ECO.M.023-buyer-to-member` | Buyer (exit state of ECO.SYS.001) → 1 (basic member) | `03-methods/ECO.M.023-buyer-to-member.md` |

The transitions `1→2→3→4` do not yet have separate `ECO.M.NNN` methods. Evidence is limited to the IWE Workshop's level-4 example. Its hot-seat Practice can inform future method definitions.

## Related systems

- `ECO.SYS.002-community.md` — Community is the Supersystem. Each Community Member is part of the Aggregate.
- `ECO.SYS.001-lead.md` — Lead is the preceding status.
- `ECO.PIPE.002-production-pipeline.md` — Talent Development Funnel coordinates the transitions `2→3→4`.

## Scenarios

1. **A graduate of the Personal AI Workshop receives an IWE Workshop subscription for 1–3 months.** The automatic transition from buyer to state 1 (basic member) still needs clarification.
2. **A hot-seat Case Review in the IWE Workshop helps a participant become a Mentor.** This is transition `2→3` and marks the start of talent development.
3. **An IWE Workshop graduate creates a spin-off Marathon.** This is transition `3→4`. The spin-off is an example of a secondary funnel within the Community and a candidate for a new method or system.

