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
summary: 'A person who leaves us their contact details and has not yet paid: from
  first contact to first genuine payment'
type: sys
valid_from: 2026-07-10
---

# [ECO.SYS.001] Lead

> **Status: draft.** The pack owner revised the definition and states on 30 December 2026.

## Definition

A **lead** is a person who leaves us their contact details and has not yet paid. Contact can take the form of a Community of Engineer-Managers account, a seminar registration, joining a Telegram chat, or any other record that lets us identify and message the person. The pack owner adopted this definition on 30 December 2026.

- A person who does not know about us or reads our materials without leaving contact details is not yet a lead. The Promotion Funnel (`ECO.PIPE.001`) describes their states.
- A person who tries open methods without an account or contact details is not a lead either: we do not know who they are.
- Contact and readiness are separate signals. A person can join the chat without recognizing the problem as their own. They are a lead, but it is too early to make a sales offer.

**Degrees on the platform qualification scale** (`DP.ROLE.067`): Interested Person and Undecided Participant count as leads until payment. First-Year Student counts as a buyer. The Lead system covers more than these degrees: someone in the chat without a Community of Engineer-Managers account does not yet have a degree.

## Owner

The head of promotion (`DP.ROLE.082`) owns the domain content: lead types and reasons why transitions remain incomplete. Only the R5 Architect can change the system structure, including this schema and any new top-level states.

## Instance level

`instance_level: yes` — Lead has instances in the Neon database.

## States

| # | State | Description | Entry/exit point |
|---|-----------|----------|---------------------|
| 1 | **left contact details** | We have contact details, but the person has not produced a first version of their work. This usually corresponds to state 4 in `ECO.PIPE.001`, or states 1–3 if contact occurs early. | System entry: we obtain contact details. |
| 2 | **tried it** | The person has produced a first version of their work but has not paid (state 5 in the funnel). | Transition `1→2`: the person produces a first version. Alternatively, the person enters the system in this state if they try the method anonymously before leaving contact details. |
| 3 | **buyer** *(boundary state)* | Someone makes the first genuine payment for the person. | A transition from state 1 or 2 exits ECO.SYS.001 (method `ECO.M.022-lead-to-buyer`). |

State 3 is a **boundary state** (see Boundary states below). The instance leaves the Lead system and enters an intermediate state before reaching `ECO.SYS.002` or `ECO.SYS.003`.

## Boundary

**The system includes:** a person we can contact who has not yet reached their first genuine payment, regardless of the channel (marketing, one-to-one mentoring, or referral).

**The system does NOT include:**
- A person we cannot contact: someone unknown to us, a reader, or an anonymous user of open methods.
- A buyer after payment (see Boundary states).
- A Community Member (`ECO.SYS.003`): a different system, a different role, and a different set of methods.
- A separate classification of why leads decline or drop out. This remains in the backlog for conversion metrics.

## Boundary states

**Buyer (exit state of `ECO.M.022-lead-to-buyer`).** A person for whom someone makes the first genuine payment. The person pays themselves, or a company pays on their behalf. The system records what they bought separately: the subscription, a marathon, a practicum, or the IWE Workshop. A free place or an administrative payment of 1 ruble does not make someone a buyer. The pack owner confirmed this on 30 December 2026.

On 11 July 2026, the decision was to model Buyer as a named boundary, NOT as a separate Pack system. The gap analysis for the Pack-to-database mapping found no buyer table in Neon that lacked a natural place in `ECO.SYS.001/002/003`. The transition uses the composite event `#11 lead.CLAIM` + `#3 payment.PAYMENT(succeeded)`. When the purchase is for the subscription, `#4 subscription.CONTRACT` then takes over. The model does not add `ECO.SYS.004-buyer`.

The database mapping confirms the structure set out in `ECO.SC.003`: three systems (Lead, Community, and Community Member) and two funnels.

## Invariants

1. Every lead who enters the Promotion Funnel has a traceable state throughout the funnel (see `ECO.SC.003`, Invariant).
2. A lead exists only once we have contact details. A person can enter in state 1 or directly in state 2. The first version of their work marks the transition `1→2`, not a message from us.
3. The transition from state 1 or 2 to state 3 is irreversible within ECO.SYS.001. The lead does not return to state 1 or 2. If someone shows renewed interest after declining, either create a new Lead instance or explicitly reactivate the existing one. The model does not yet formalize this.

## Methods

| Method | Transition | File |
|-------|---------|------|
| `ECO.M.022-lead-to-buyer` | `1 or 2 → 3 (buyer, boundary state)` | `03-methods/ECO.M.022-lead-to-buyer.md` |
| `ECO.M.024-lead-persona-verification` | No state transition. Checks communication quality during transitions `1→2` and `2→3`. | `03-methods/ECO.M.024-lead-persona-verification.md` |

## Related systems

- `ECO.SYS.002-community.md` — a lead reaches Community indirectly through `ECO.M.023-buyer-to-member`, not directly from ECO.SYS.001.
- `ECO.SYS.003-community-member.md` — the adjacent system that represents Community Member status.
- `ECO.PIPE.001-promotion-pipeline.md` — coordinates the lead's full path through the methods of this system.

## Scenarios

1. **A lead completed a diagnostic in the bot but did not produce anything or buy anything.** They remain in state 1. They move to state 2 when they produce a first version of their work.
2. **A marathon mentor exchanges one-to-one messages with a lead.** Before sending a message, the mentor can run `ECO.M.024-lead-persona-verification` (see `ECO.SC.003`, scenario 3).
3. **A lead pays for a marathon.** They transition `2→3`, exit ECO.SYS.001 through `ECO.M.022-lead-to-buyer`, and enter the buyer boundary state.

