---
consumer: the head of promotion (DP.ROLE.082), Talent Development Funnel (ECO.PIPE.002)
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
summary: The ecosystem Community grows as Buyers become Community Members through
  ECO.M.023. The Community is a system with its own collective state, including size
  and activity. It is more than the sum of its Community Members.
type: sys
valid_from: 2026-07-10
---

# [ECO.SYS.002] Community

> **Status: draft.**

## Owner

The head of promotion (`DP.ROLE.082`) owns the domain content, including activity criteria and active core membership. Only the R5 Architect can change the structure.

## Instance level

`instance_level: yes` — The database represents the Community as a collective entity by aggregating Community Member records and metrics.

**Important (Object ≠ Description, FPF A.7):** `ECO.SYS.002-community.md` describes Community as a system type, not its current roster. The roster consists of instances of the type described in `ECO.SYS.003-community-member.md`, aggregated through membership.

## States

The Community has a collective state. Unlike a Lead or a Community Member, it has no individual lifecycle:

| # | State | Description |
|---|-------|-------------|
| 1 | **passive base** | The Community exists but has no active core. Members have basic membership but do not engage. |
| 2 | **active core forming** | Some Community Members become active subscribers (see `ECO.SYS.003`), and a stable cohort forms. |
| 3 | **active core** | A stable cohort of Community Members has current subscriptions or actively participates. The Talent Development Funnel (`ECO.PIPE.002`) works with this cohort. |

The transitions `1→2→3` track changes in the Community as a whole. The collective state changes as more Community Members make the individual transitions described in `ECO.SYS.003`.

## Boundary

**The system includes:** Everyone who becomes a Buyer and completes the transition through `ECO.M.023-buyer-to-member`, from passive members to the active core.

**The system does NOT include:**
- A Lead who has not completed the transition (`ECO.SYS.001`).
- An individual Community Member's Trajectory (Mentor → Master). `ECO.SYS.003` describes that Trajectory; the Community only aggregates member states.
- Smaller Marathons or themed activities within the active core. These internal secondary funnels are candidates for a separate Method or system.

## Boundary states

Unlike ECO.SYS.001, the Community has no boundary states that could become separate systems. The Community does not transition into another system. Its membership grows or shrinks.

## Invariants

1. The Community gains members only through the explicit transition Method (`ECO.M.023-buyer-to-member`). Every membership has a traceable source.
2. The active core (state 3) is a subset of the Community, not a separate population. Everyone in the core remains a Community Member (`ECO.SYS.003`).
3. The Community has only an aggregate state. See `ECO.SYS.003` for each person's status.

## Methods

| Method | Transition | File |
|--------|------------|------|
| `ECO.M.023-buyer-to-member` | Buyer (a boundary state of ECO.SYS.001) → entry into ECO.SYS.002/003 | `03-methods/ECO.M.023-buyer-to-member.md` |

The Community moves through states `1→2→3` as more Community Members make the individual transitions described in `ECO.SYS.003`. The Methods for forming the active core are not yet formalized.

## Related systems

- `ECO.SYS.001-lead.md` — the source of new Community Members.
- `ECO.SYS.003-community-member.md` — describes individual status within the Community.
- `ECO.PIPE.001-promotion-pipeline.md` — brings in new Community Members (Lead → Buyer → Community Member).
- `ECO.PIPE.002-production-pipeline.md` — works with the active core (state 3).

## Scenarios

1. **A graduate of the Personal AI Practicum becomes a Community Member.** The graduate joins the Community through `ECO.M.023-buyer-to-member`.
2. **The Composure Practicum's cohort format gives rise to a small community as a side effect.** The small community forms within a cohort before its participants become full Community Members of the wider ecosystem. This is a boundary case that needs clarification.
3. **The IWE Workshop sustains the active core.** The Community is in state 3 (active core).

