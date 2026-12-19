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
summary: The ecosystem Community gains new Members when Buyers transition through
  ECO.M.023. It is a system with a collective state (size and activity) that is more
  than the sum of its Members.
type: sys
valid_from: 2026-07-10
---

# [ECO.SYS.002] Community

> **Status: draft.**

## Owner

The head of promotion (`DP.ROLE.082`) owns the Domain content (activity criteria and core composition). Route all structural changes through the R5 Architect.

## Instance level

`instance_level: yes` — The database represents the Community as a collective entity through a member Aggregate and its metrics.

**Important (Object ≠ Description, FPF A.7):** `ECO.SYS.002-community.md` describes the Community as a System type, not as a list of current Members. The current membership consists of instances of the type described in `ECO.SYS.003-community-member.md`, grouped by membership in the Community.

## States

The Community has a collective state that aggregates the states of its Members. Unlike a Lead or a Community Member, it does not have an individual lifecycle:

| # | State | Description |
|---|-------|-------------|
| 1 | **passive base** | The Community exists but has no active core. Members have basic membership but do not engage. |
| 2 | **active core forming** | Some Members move to the “active subscriber” state (see `ECO.SYS.003`), and a stable cohort forms. |
| 3 | **active core** | The Community has a stable cohort of Members who have a current subscription or are actively engaged. The Talent Development Funnel (`ECO.PIPE.002`) works with this cohort. |

Unlike Lead transitions, `1→2→3` tracks changes in an aggregate metric, not changes for an individual. The metric changes as individual transitions in `ECO.SYS.003` accumulate.

## Boundary

**Inside the System:** Everyone who becomes a Buyer and transitions through `ECO.M.023-buyer-to-member`, from passive Members to the active core.

**Outside the System:**
- A Lead who has not made the transition (`ECO.SYS.001`).
- A Member's individual Trajectory (Mentor → Master). `ECO.SYS.003` tracks that Trajectory. The Community only aggregates individual states.
- Smaller Marathons and themed activities within the active core. These are secondary internal funnels and may warrant a separate Method or System.

## Boundary states

The Community has no separate boundary states that could become new Systems, unlike ECO.SYS.001. The Community does not transition into another System. Its membership grows or shrinks.

## Invariants

1. New Members enter the Community only through the explicit transition Method (`ECO.M.023-buyer-to-member`). Every membership has a traceable source.
2. The active core (state 3) is a subset of Community Members, not a separate population. Everyone in the core remains a Community Member (`ECO.SYS.003`).
3. The Community is an aggregate System. It does not track any one person's state. See `ECO.SYS.003` for individual status.

## Methods

| Method | Transition | File |
|--------|------------|------|
| `ECO.M.023-buyer-to-member` | Buyer (boundary state of ECO.SYS.001) → entry into ECO.SYS.002/003 | `03-methods/ECO.M.023-buyer-to-member.md` |

The Methods for forming the active core (collective state `1→2→3`) are not yet formalized. They depend on the accumulation of individual transitions in `ECO.SYS.003`.

## Related systems

- `ECO.SYS.001-lead.md` — Lead: the source of new Community Members.
- `ECO.SYS.003-community-member.md` — Community Member: tracks individual status within the Community.
- `ECO.PIPE.001-promotion-pipeline.md` — Promotion Funnel: brings in new Members (Lead → Buyer → Community Member).
- `ECO.PIPE.002-production-pipeline.md` — Talent Development Funnel: works with the active core (state 3).

## Scenarios

1. **A Personal AI Workshop graduate becomes a Community Member.** The graduate joins the Community through `ECO.M.023-buyer-to-member`.
2. **The Composure Workshop's group format creates a small community within a cohort as a side effect.** This community forms before participants become full Members of the wider ecosystem Community. This boundary case needs clarification.
3. **The IWE Workshop sustains the active core.** The Community is in state 3 (active core).

