---
created: 2026-07-10
epistemic_stage: forming
id: ECO.M.022
last_updated: 2026-07-23
related:
  see_also:
  - ECO.M.023
  uses:
  - ECO.SYS.001
s2r_families:
- F1
status: draft
summary: Method for moving a Lead from the 'completed first contact' state to the
  'buyer' boundary state, when the Lead's view of the world or of themselves changes
type: method
valid_from: 2026-07-10
---

# Method: Lead → Buyer

## 1. Definition

This Method moves a Lead (`ECO.SYS.001`, state 2, “completed first contact or diagnosis”) to the “buyer” boundary state. At this point, the Lead leaves the Lead System and decides whether to buy or join. The Method uses communication to change how the Lead sees the world or themselves.

## Forces

_(Optional) The competing pressures the Method balances._

| Force | Tension |
|-------|---------|
| Clear Pack typing boundary ↔ temptation to describe the psychological mechanism | The Method defines the transition point. §4, “Does not cover,” explicitly excludes the decision-making mechanism, including the marketing funnel and the psychology of choice. Keeping that material out takes deliberate effort. |
| Keeping the model lean ↔ operational convenience of having an object | §5 states that the model does not create `ECO.SYS.004-buyer`. The transition is a composite event (`#11 lead.CLAIM` + `#3 payment.PAYMENT`), not a persistent entity. CRM and reporting would be easier if they could treat the buyer as an object. |
| General Method definition ↔ only one verified example | §2 defines the input and output in terms of the general `ECO.SYS.001` System, but §3 gives only one instance-level example. |

## 2. Input/output

- **Input:** A Lead in state 2 (completed first contact). The Lead may also have passed the communication quality check (`ECO.M.024-lead-persona-verification`, `may`).
- **Output:** The instance exits `ECO.SYS.001` and enters the “buyer” boundary state. This state is not a separate Pack System. See the “Boundary states” section of `ECO.SYS.001-lead.md`.

## 3. Instance-level example

The Systematic Marathon is the first paid Step. It starts to change how the Lead sees the world or themselves. A composite trigger starts the automated onboarding sequences. This is how the Method works in the Personal Development Domain.

## 4. Does not cover

- The exact decision-making mechanism, including the marketing funnel and the psychology of choice. This is operational content outside the scope of Pack typing.
- The subsequent “buyer → Community Member” transition. A separate Method covers it: `ECO.M.023-buyer-to-member`.
- A bridge to a subscription or payment table, if the database later adds one.

## 5. Open question — resolved on 11 July 2026

The gap matrix (item 1 in the “Gap matrix” section of `ECO.MAP.BIND.001-pack-to-db.md`) found no separate “buyer” table in Neon that needed a mapping beyond `ECO.SYS.001/002/003`. The database represents the transition as the composite event `#11 lead.CLAIM` + `#3 payment.PAYMENT(succeeded)`, not as a persistent entity. The model does not create `ECO.SYS.004-buyer`. The Method output remains a named boundary of `ECO.SYS.001`, now with an explicit database equivalent.

## Bias-Annotation (tentative)

Tentative — the card is in draft/forming status. Practice has not yet calibrated it.

| Bias | Direction of distortion |
|------|--------------------------|
| Example mistaken for the boundary | Readers may take the Systematic Marathon in §3 as the definition of the Method instead of focusing on the general `ECO.SYS.001` boundary in §2. They may read the Method as specific to the Marathon rather than as a general pattern. |
| Technical implementation overshadows the Method | The composite event in §5 (`payment.PAYMENT succeeded`) can draw attention to database mechanics and away from the question in §1 and §3: what changes in how the Lead sees themselves or the world? |
| Readers overlook what the Method excludes | Practitioners may return to the psychology of choice even though §4 explicitly excludes it. They may find it more engaging and easier to grasp than the formal boundary state. |

