---
consumer: Alyona (Promotion Lead), Production Pipeline (ECO.PIPE.002)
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
summary: The ecosystem Community grows as new Members join through ECO.M.023 after
  becoming Buyers. It is an object system with a collective state (size and activity)
  that is more than the sum of its Members.
type: sys
valid_from: 2026-07-10
---

# [ECO.SYS.002] Community

> **Status: draft.** Source: Alyona's report, system 2 of 5.

## Owner

Alyona Chaykovskaya (`DP.ROLE.082`) owns the domain content, including the activity criteria and who belongs to the core. Only the R5 Architect handles structural changes.

## Instance level

`instance_level: yes` — The database represents the Community as a collective entity with a member Aggregate and metrics.

**Important (Object ≠ Description, FPF A.7):** `ECO.SYS.002-community.md` describes the Community as a system class (type), not its current roster. The roster consists of instances of the type defined in `ECO.SYS.003-community-member.md`, aggregated through membership.

## States

The Community has a collective state. Unlike a Lead or a Member, it has no individual lifecycle. Its state reflects the Aggregate:

| # | State | Description |
|---|-------|-------------|
| 1 | **passive base** | The Community exists, but it has no active core. Members hold basic membership without taking part. |
| 2 | **active core forming** | Some Members move to the "active subscriber" state (see `ECO.SYS.003`), and a stable cohort forms. |
| 3 | **active core** | A stable cohort of Members maintains current subscriptions or stays engaged. `ECO.PIPE.002` works with this cohort. |

Unlike Lead transitions, `1→2→3` describes changes in the collective state. The aggregate metric changes as individual transitions in `ECO.SYS.003` accumulate.

## Boundary

**The system includes:** Everyone who becomes a Buyer and joins through `ECO.M.023-buyer-to-member`, from passive Members to the active core.

**The system does NOT include:**
- A Lead who has not made the transition (`ECO.SYS.001`).
- An individual Member's Trajectory (Mentor → Master). `ECO.SYS.003` covers the individual Trajectory. The Community only aggregates Member data.
- Smaller Marathons or themed activities within the active core. These "internal secondary funnels" are outside the current scope and are candidates for a separate Method or System.

## Boundary states

Unlike ECO.SYS.001, the Community has no boundary states that are candidates for a new System. It does not transition out of the System. Its membership grows or shrinks.

## Invariants

1. New Members join only through the explicit transition Method (`ECO.M.023-buyer-to-member`). Membership never arises without a traceable source.
2. The active core (state 3) is a subset of Community Members, not a separate population. Everyone in the core remains a Community Member (`ECO.SYS.003`).
3. The Community is an aggregate System and does not track individual states. For an individual's status, see `ECO.SYS.003`.

## Methods

| Method | Transition | File |
|--------|------------|------|
| `ECO.M.023-buyer-to-member` | Buyer (boundary state of ECO.SYS.001) → entry into ECO.SYS.002/003 | `03-methods/ECO.M.023-buyer-to-member.md` |

The Methods for forming the active core (collective state transitions `1→2→3`) depend on the accumulation of individual transitions in `ECO.SYS.003`. They remain candidates for formalization.

## Related systems

- `ECO.SYS.001-lead.md` — source of new Members.
- `ECO.SYS.003-community-member.md` — individual status within the Community.
- `ECO.PIPE.001-promotion-pipeline.md` — brings in new Members (Lead → Buyer → Member).
- `ECO.PIPE.002-production-pipeline.md` — works with the active core (state 3).

## Scenarios

1. **A Personal AI Workshop graduate becomes a Community Member.** The graduate joins through `ECO.M.023-buyer-to-member`, adding to the Community's membership.
2. **A Composure Workshop cohort forms a small community as a side effect of working together.** The small community forms before participants become full Members of the ecosystem Community. This boundary case needs clarification.
3. **The Iron Man Workshop sustains the active core.** The Community is in state 3 (active core).

