---
consumer: Head of promotion, Promotion Funnel (ECO.PIPE.001)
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
summary: A prospective ecosystem participant who has not yet bought or joined. A Lead
  is an object system with a traceable state throughout the Promotion Funnel.
type: sys
valid_from: 2026-07-10
---

# [ECO.SYS.001] Lead

> **Status: draft.**

## Owner

The head of promotion (`DP.ROLE.082`) owns the Domain content: Lead types and reasons why transitions do not complete. The head of promotion makes changes to the System structure, including this schema and any new top-level states, only through the R5 Architect.

## Instance level

`instance_level: yes` — Leads have instances in the Neon database.

## States

| # | State | Description | Entry/exit point |
|---|-------|-------------|------------------|
| 1 | **Cold** | Has had no contact with the ecosystem | System entry point (Lead creation) |
| 2 | **Completed initial contact or assessment** | Has interacted with the ecosystem, for example through the Navigator bot or the R28 Diagnostician, but has not bought | Transition `1→2` — apply the communication verification Method here |
| 3 | **Buyer** *(boundary state)* | Has decided to buy or join | Transition `2→3` = exit from ECO.SYS.001 (Method `ECO.M.022-lead-to-buyer`) |

State 3 is a **boundary state** (see Boundary states below). The instance leaves the Lead system and enters an intermediate state before `ECO.SYS.002` or `ECO.SYS.003`.

## Boundary

**In scope:** any contact with the ecosystem before purchase or joining, regardless of channel (marketing, 1:1 contact with a Mentor, or organic discovery).

**Out of scope:**
- A Buyer who has decided to buy is already outside ECO.SYS.001 (see Boundary states).
- A Community Member (`ECO.SYS.003`) belongs to a different System, with a different Role and set of Methods.
- A separate classification of why Leads decline or drop out remains in the Backlog for conversion metrics.

## Boundary states

**Buyer (output state of `ECO.M.022-lead-to-buyer`).** Buyer is a named boundary state, NOT a separate Pack System. This decision was finalized on 11 July 2026. The Pack-to-database gap matrix (`07-map/ECO.MAP.BIND.001-pack-to-db.md`, Gap Matrix, item 1) identifies no separate Buyer table in Neon that needs to be modeled outside `ECO.SYS.001/002/003`. A composite event implements the transition: `#11 lead.CLAIM` + `#3 payment.PAYMENT(succeeded)`, immediately followed by `#4 subscription.CONTRACT`. The model does not define `ECO.SYS.004-buyer`.

The Neon implementation confirms the structure described in `ECO.SC.003`: three object systems (Lead, Community, and Community Member) and two funnels.

## Invariants

1. Every Lead that enters the Promotion Funnel has a traceable state throughout the funnel (see the Invariant section of `ECO.SC.003`).
2. The transition `Cold → Completed initial contact` requires an explicit interaction Method, such as a marketing trigger, contact with a Mentor, or organic discovery. A Lead does not change state on its own.
3. Transition `2→3` (to Buyer) is irreversible within ECO.SYS.001. A Lead does not return to Cold or Warm. Renewed interest after a Lead declines calls for a new Lead instance or explicit reactivation. This behavior is not yet formalized.

## Methods

| Method | Transition | File |
|--------|------------|------|
| `ECO.M.022-lead-to-buyer` | `2 (completed initial contact) → 3 (Buyer, boundary state)` | `03-methods/ECO.M.022-lead-to-buyer.md` |
| `ECO.M.024-lead-persona-verification` | Does not change the state. Checks communication quality at `1→2` and `2→3`. | `03-methods/ECO.M.024-lead-persona-verification.md` |

## Related systems

- `ECO.SYS.002-community.md` — a Lead reaches the Community indirectly through `ECO.M.023-buyer-to-member`, not directly from ECO.SYS.001.
- `ECO.SYS.003-community-member.md` — the adjacent System that models Community Member status.
- `ECO.PIPE.001-promotion-pipeline.md` — the Promotion Funnel coordinates the Lead's entire path through this System's Methods.

## Scenarios

1. **A Lead completes the Navigator bot flow but does not buy the Marathon.** The Lead moves from Cold to Completed initial contact or assessment. The Lead can remain in state 2 indefinitely.
2. **A Marathon Mentor exchanges 1:1 messages with a Lead.** Before sending a message, the Mentor can run `ECO.M.024-lead-persona-verification` (see scenario 3 in `ECO.SC.003`).
3. **A Lead decides to buy the Marathon.** The Lead moves through `2→3`, exits ECO.SYS.001 through `ECO.M.022-lead-to-buyer`, and enters the Buyer boundary state.

