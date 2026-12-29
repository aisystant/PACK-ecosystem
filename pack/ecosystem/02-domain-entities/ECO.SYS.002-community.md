---
consumer: Head of promotion, Talent Development Funnel (ECO.PIPE.002)
id: ECO.SYS.002
layer: L1-Promotion
name: Community
related:
  realizes:
  - ECO.SC.003
  see_also:
  - ECO.SYS.001
  - ECO.SYS.003
  - ECO.PIPE.002
  uses: []
s2r_families:
- F1
status: draft
summary: The ecosystem's community grows as buyers join through ECO.M.023. It is a
  system with a collective state, including size and activity, that is more than the
  sum of its members.
type: sys
valid_from: 2026-07-10
---

# [ECO.SYS.002] Community

> **Status: draft.**

## Owner

The head of promotion (`DP.ROLE.082`) owns the domain content, including the activity criteria and the composition of the core. Only the R5 Architect can change the structure.

## Instance level

`instance_level: yes` — The database represents the community as a collective entity through a member aggregate and metrics.

**Important (Object ≠ Description, FPF A.7):** `ECO.SYS.002-community.md` describes the community as a system type. It does not list the current members. The system represents individual members as instances of the type described in `ECO.SYS.003-community-member.md` and aggregates them through membership.

## States

The community has a collective state. Unlike a Lead or a Community Member, it does not have an individual lifecycle. Its state reflects the membership as a whole:

| # | State | Description |
|---|-----------|----------|
| 1 | **passive base** | The community exists but has no active core. Members have basic membership and do not yet participate. |
| 2 | **active core forming** | Some members become active subscribers (see `ECO.SYS.003`), and a stable cohort emerges. |
| 3 | **active core** | A stable cohort of members maintains an active subscription or stays engaged. The Talent Development Funnel (`ECO.PIPE.002`) works with this cohort. |

The `1→2→3` transitions apply to the community as a whole, not to individuals. The collective state changes as more members make the individual transitions described in `ECO.SYS.003`.

## Boundary

**The system includes:** everyone who becomes a buyer and joins through `ECO.M.023-buyer-to-member`, from passive members to the active core.

**The system does not include:**
- An individual Lead who has not made the transition (`ECO.SYS.001`).
- An individual member's trajectory (mentor → master). `ECO.SYS.003` covers that trajectory. The community only aggregates member data.
- Smaller challenges and themed activities within the active core. These internal secondary funnels may warrant a separate method or system.

## Boundary states

Unlike ECO.SYS.001, the community has no distinct boundary states that could warrant a separate system. The community does not transition out of the system. Its membership grows or shrinks.

## Invariants

1. New members join only through the explicit transition method (`ECO.M.023-buyer-to-member`). Every membership has a traceable source.
2. The active core (state 3) is a subset of the community, not a separate population. Everyone in the core remains a Community Member (`ECO.SYS.003`).
3. The community is an aggregate system. It does not track individual states. For an individual's status, see `ECO.SYS.003`.

## Methods

| Method | Transition | File |
|-------|---------|------|
| `ECO.M.023-buyer-to-member` | Buyer (a boundary state of ECO.SYS.001) → entry into ECO.SYS.002/003 | `03-methods/ECO.M.023-buyer-to-member.md` |

The methods for forming an active core (the `1→2→3` progression in the collective state) are not yet formalized. The progression depends on the accumulation of individual transitions in `ECO.SYS.003` and is a candidate for future formalization.

## Related systems

- `ECO.SYS.001-lead.md` — source of new members.
- `ECO.SYS.003-community-member.md` — individual status within the community.
- `ECO.PIPE.001-promotion-pipeline.md` — Promotion Funnel. Brings in new members (Lead → Buyer → Community Member).
- `ECO.PIPE.002-production-pipeline.md` — Talent Development Funnel. Works with the active core (state 3).

## Scenarios

1. **A graduate of the Personal AI Practicum becomes a Community Member.** The graduate joins the community through `ECO.M.023-buyer-to-member` (level 3).
2. **The cohort format of the Composure Practicum gives rise to a small community as a side effect.** At level 2, the community forms within an individual cohort before participants become full members of the wider ecosystem community. This boundary case needs clarification.
3. **The IWE Workshop sustains the active core.** The community is in state 3 (active core), corresponding to level 4.

