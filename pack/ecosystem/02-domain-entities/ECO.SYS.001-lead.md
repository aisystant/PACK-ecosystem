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
summary: A potential ecosystem participant who has not yet bought or joined. The Lead
  is an object system with a traceable state throughout the Promotion Funnel.
type: sys
valid_from: 2026-07-10
---

# [ECO.SYS.001] Lead

> **Status: draft.**

## Owner

The Head of Promotion (`DP.ROLE.082`) owns the domain content: Lead types and reasons why transitions do not complete. The Head of Promotion makes structural changes, such as revising this schema or adding top-level states, only through the R5 Architect.

## Instance level

`instance_level: yes` — Lead instances exist in the Neon database.

## States

| # | State | Description | Entry/exit point |
|---|-------|-------------|------------------|
| 1 | **cold** | Has not interacted with the ecosystem | System entry (Lead creation) |
| 2 | **completed first contact or diagnostic assessment** | Has interacted with the ecosystem, for example through the Navigator Bot or the R28 Diagnostician, but has not bought anything | Transition `1→2` — apply the communication verification method here |
| 3 | **buyer** *(boundary state)* | Has decided to buy or join | Transition `2→3` — exit from ECO.SYS.001 via `ECO.M.022-lead-to-buyer` |

State 3 is a **boundary state** (see Boundary states below). The instance leaves the Lead system and enters an intermediate state before reaching `ECO.SYS.002` or `ECO.SYS.003`.

## Boundary

**In scope:** Any contact with the ecosystem before a purchase or membership begins, regardless of the channel (marketing, one-on-one contact with a Mentor, or organic discovery).

**Out of scope:**
- A buyer who has decided to buy is outside ECO.SYS.001 (see Boundary states).
- A Community Member (`ECO.SYS.003`) belongs to a different system, with a different role and set of methods.
- A separate classification of why Leads decline or drop out remains in the Backlog for conversion metrics.

## Boundary states

**Buyer (exit state of `ECO.M.022-lead-to-buyer`).** On 11 July 2026, the decision was to treat Buyer as a named boundary state, not a separate Pack system. Neon has no separate buyer table. The transition uses a composite event: `#11 lead.CLAIM` + `#3 payment.PAYMENT(succeeded)`, immediately followed by `#4 subscription.CONTRACT`. The Pack does not define `ECO.SYS.004-buyer`.

The database event sequence supports the model in `ECO.SC.003`: three object systems (Lead, Community, Community Member) and two funnels.

## Invariants

1. Every Lead who enters the Promotion Funnel has a traceable state throughout the funnel (see the invariant in `ECO.SC.003`).
2. The transition from `cold` to `completed first contact or diagnostic assessment` requires an explicit interaction method, such as a marketing trigger, contact with a Mentor, or organic discovery. A Lead does not advance on its own.
3. Transition `2→3` (to buyer) is irreversible within ECO.SYS.001. The Lead does not return to the cold or warm state. Renewed interest after a refusal requires a new Lead instance or explicit reactivation. The Pack does not yet formalize this process.

## Methods

| Method | Transition | File |
|--------|------------|------|
| `ECO.M.022-lead-to-buyer` | `2` (first contact complete) → `3` (buyer, boundary state) | `03-methods/ECO.M.022-lead-to-buyer.md` |
| `ECO.M.024-lead-persona-verification` | No state transition. Checks communication quality during transitions `1→2` and `2→3`. | `03-methods/ECO.M.024-lead-persona-verification.md` |

## Related systems

- `ECO.SYS.002-community.md` — A Lead reaches the Community through `ECO.M.023-buyer-to-member`, rather than directly from ECO.SYS.001.
- `ECO.SYS.003-community-member.md` — The adjacent system for Community Member status.
- `ECO.PIPE.001-promotion-pipeline.md` — Manages the Lead's entire path using the methods of this system.

## Scenarios

1. **A Lead interacts with the Navigator Bot but does not buy the Marathon.** The Lead moves from cold to completed first contact or diagnostic assessment and stays in state 2 indefinitely.
2. **A Marathon Mentor exchanges one-on-one messages with a Lead.** Before sending a message, the Mentor can run `ECO.M.024-lead-persona-verification` (see scenario 3 in `ECO.SC.003`).
3. **A Lead decides to buy the Marathon.** The Lead makes transition `2→3`, exits ECO.SYS.001 via `ECO.M.022-lead-to-buyer`, and enters the buyer boundary state.

