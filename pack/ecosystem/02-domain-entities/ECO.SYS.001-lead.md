---
consumer: Alyona (Promotion Lead), Promotion Funnel (ECO.PIPE.001)
id: ECO.SYS.001
layer: L1-Promotion
name: Lead
related:
  realizes:
  - ECO.SC.003
  see_also:
  - ECO.SYS.002
  - ECO.SYS.003
  - ECO.PIPE.001
  uses: []
s2r_families:
- F1
status: draft
summary: A prospective ecosystem participant who has not yet purchased or joined.
  This system object has a traceable state throughout the Promotion Funnel.
type: sys
valid_from: 2026-07-10
---

# [ECO.SYS.001] Lead

> **Status: draft.** The states draw on Alyona's presentation and an edge case from the token-level implementation.

## Owner

Alyona Chaikovskaya (`DP.ROLE.082`) owns the domain content: Lead types and reasons why transitions do not complete. She makes structural changes, including changes to this schema and additions to the top-level states, only through the R5 Architect.

## Instance level

`instance_level: yes` — Lead instances reside in the Neon database.

## States

| # | State | Description | Entry/exit point |
|---|-----------|----------|---------------------|
| 1 | **cold** | Has not interacted with the ecosystem | System entry (Lead creation) |
| 2 | **completed first contact or diagnostic** | Has interacted with the ecosystem, for example through the navigator bot or the R28 Diagnostician, but has not purchased | Transition `1→2` is where the communication verification method applies |
| 3 | **Buyer** *(boundary state)* | Decides to purchase or join | Transition `2→3` marks the exit from ECO.SYS.001 (method `ECO.M.022-lead-to-buyer`) |

State 3 is a **boundary state** (see Boundary states below): the instance leaves the Lead system and enters an intermediate state before moving to `ECO.SYS.002` or `ECO.SYS.003`.

## Boundary

**In scope:** any contact with the ecosystem before purchase or joining, regardless of channel (marketing, 1:1 mentoring, or organic discovery).

**Out of scope:**
- A Buyer who has decided to purchase is already outside ECO.SYS.001 (see Boundary states).
- A Community Member (`ECO.SYS.003`) belongs to a different system, with a different role and a different set of methods.
- A separate classification of why Leads decline or drop out remains in the backlog under conversion metrics.

## Boundary states

**Buyer (exit state of `ECO.M.022-lead-to-buyer`).** Buyer is a named boundary state, NOT a separate Pack system. The decision dates to 11 July 2026. The gap matrix for the Pack-to-database bridge (`07-map/ECO.MAP.BIND.001-pack-to-db.md`, Gap Matrix, item 1) identifies no Buyer table in Neon that lacks a natural place in `ECO.SYS.001/002/003`. A composite event implements the transition: `#11 lead.CLAIM` + `#3 payment.PAYMENT(succeeded)`, immediately followed by `#4 subscription.CONTRACT`. The model does not define `ECO.SYS.004-buyer`.

Empirical evidence confirms the symmetry defined in `ECO.SC.003`: three object systems (Lead, Community, and Community Member) and two funnels.

## Invariants

1. Every Lead that enters the Promotion Funnel has a traceable state throughout the funnel (see the Invariant section of `ECO.SC.003`).
2. The `cold → completed first contact` transition requires an explicit interaction method, such as a marketing trigger, mentoring, or organic discovery. A Lead does not change its own state.
3. Transition `2→3` (to Buyer) is irreversible within ECO.SYS.001. The Lead does not return to cold or warm. Renewed interest after a refusal requires either a new Lead instance or explicit reactivation. The model does not yet formalize this case.

## Methods

| Method | Transition | File |
|-------|---------|------|
| `ECO.M.022-lead-to-buyer` | `2 (completed first contact) → 3 (Buyer, boundary state)` | `03-methods/ECO.M.022-lead-to-buyer.md` |
| `ECO.M.024-lead-persona-verification` | No state transition. Checks communication quality at `1→2` or `2→3`. | `03-methods/ECO.M.024-lead-persona-verification.md` |

## Related systems

- `ECO.SYS.002-community.md` — the Lead reaches Community indirectly through `ECO.M.023-buyer-to-member`, not directly from ECO.SYS.001.
- `ECO.SYS.003-community-member.md` — the adjacent system for Community Member status.
- `ECO.PIPE.001-promotion-pipeline.md` — orchestrates the Lead's full journey through the methods of this system.

## Scenarios

1. **A Lead completes the navigator bot flow but does not buy the Marathon.** The Lead moves from cold to completed first contact or diagnostic and stays in state 2 indefinitely (a level 0 edge case in the token-level implementation).
2. **A Marathon Mentor exchanges 1:1 messages with a Lead.** Before sending a message, the Mentor can run `ECO.M.024-lead-persona-verification` (see scenario 3 in `ECO.SC.003`).
3. **A Lead decides to buy the Marathon.** The Lead makes transition `2→3`, exits ECO.SYS.001 through `ECO.M.022-lead-to-buyer`, and enters the Buyer boundary state.

