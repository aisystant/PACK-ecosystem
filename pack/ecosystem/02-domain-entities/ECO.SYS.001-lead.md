---
consumer: Head of Promotion, Promotion Funnel (ECO.PIPE.001)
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
summary: A potential ecosystem participant who has not yet bought or joined, modeled
  as a system with a traceable state throughout the Promotion Funnel
type: sys
valid_from: 2026-07-10
---

# [ECO.SYS.001] Lead

> **Status: draft.**

## Owner

The head of promotion (`DP.ROLE.082`) owns the domain content: lead types and reasons why a transition does not complete. The head of promotion can change the system structure, including this schema and its top-level states, only through the R5 Architect.

## Instance level

`instance_level: yes` — the Lead system has instances in the Neon database.

## States

| # | State | Description | Entry or exit point |
|---|-----------|----------|---------------------|
| 1 | **cold** | Has not interacted with the ecosystem | Enters the system when a lead instance is created |
| 2 | **completed first contact or diagnosis** | Has interacted with the ecosystem, for example through the Navigator Bot or the R28 Diagnostician, but has not bought anything | The communication verification method applies at transition `1→2` |
| 3 | **buyer** *(boundary)* | Decides to buy or join | Transition `2→3` exits ECO.SYS.001 through `ECO.M.022-lead-to-buyer` |

State 3 is a **boundary state** (see Boundary states below). The instance leaves the Lead system and enters an intermediate stage before `ECO.SYS.002` or `ECO.SYS.003`.

## Boundary

**In scope:** any contact with the ecosystem before a purchase or membership begins, regardless of the channel (marketing, one-on-one mentoring, or organic discovery).

**Out of scope:**
- A buyer who decides to purchase is already outside ECO.SYS.001 (see Boundary states).
- A Community Member (`ECO.SYS.003`) belongs to a different system, plays a different role, and uses a different set of methods.
- A separate classification of why leads decline or drop out remains in the backlog for conversion metrics.

## Boundary states

**Buyer (output state of `ECO.M.022-lead-to-buyer`).** On 11 July 2026, the pack owner decided to treat buyer as a named boundary state, not a separate system in the pack. The pack-to-database gap matrix (`07-map/ECO.MAP.BIND.001-pack-to-db.md`, Gap Matrix, item 1) identifies no buyer table in Neon that falls outside `ECO.SYS.001/002/003`. The transition uses the composite event `#11 lead.CLAIM` + `#3 payment.PAYMENT(succeeded)`, immediately followed by `#4 subscription.CONTRACT`. The pack does not define `ECO.SYS.004-buyer`.

The database mapping confirms the structure described in `ECO.SC.003`: three systems that model objects (Lead, Community, and Community Member) and two funnels.

## Invariants

1. Every lead that enters the Promotion Funnel has a traceable state throughout the funnel (see the Invariant section of `ECO.SC.003`).
2. The transition `cold → completed first contact` requires an explicit interaction method, such as a marketing trigger, a mentor interaction, or organic discovery. A lead does not change state on its own.
3. Transition `2→3` (to buyer) is irreversible within ECO.SYS.001. A lead does not return to a cold or warm state. Renewed interest after a refusal requires a new lead instance or explicit reactivation. The system does not yet formalize this case.

## Methods

| Method | Transition | File |
|-------|---------|------|
| `ECO.M.022-lead-to-buyer` | `2 (completed first contact) → 3 (buyer, boundary state)` | `03-methods/ECO.M.022-lead-to-buyer.md` |
| `ECO.M.024-lead-persona-verification` | Checks communication quality at transitions `1→2` and `2→3` without changing the state | `03-methods/ECO.M.024-lead-persona-verification.md` |

## Related systems

- `ECO.SYS.002-community.md` — a lead reaches Community indirectly through `ECO.M.023-buyer-to-member`, not directly from ECO.SYS.001.
- `ECO.SYS.003-community-member.md` — the adjacent system that models Community Member status.
- `ECO.PIPE.001-promotion-pipeline.md` — the Promotion Funnel coordinates the lead's full journey through the methods in this system.

## Scenarios

1. **A lead uses the Navigator Bot but does not buy the Marathon.** The state changes from cold to completed first contact or diagnosis. The lead remains in state 2 indefinitely.
2. **A Marathon mentor exchanges one-on-one messages with a lead.** Before sending a message, the mentor can run `ECO.M.024-lead-persona-verification` (see scenario 3 in `ECO.SC.003`).
3. **A lead decides to buy the Marathon.** At transition `2→3`, the lead exits ECO.SYS.001 through `ECO.M.022-lead-to-buyer` and enters the buyer boundary state.

