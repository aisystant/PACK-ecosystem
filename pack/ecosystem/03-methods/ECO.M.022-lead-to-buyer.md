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
summary: A method for moving a Lead from 'completed first contact' to the 'buyer'
  boundary state—the point when the Lead changes how they see the world or themselves
  (head of promotion, system 1)
type: method
valid_from: 2026-07-10
---

# Method: Lead → Buyer

## 1. Definition

This method moves a Lead (`ECO.SYS.001`) from state 2 (“completed first contact or diagnosis”) to the “buyer” boundary state. This is the point at which the Lead exits the Lead system and decides to buy or join. The head of promotion describes the method as “getting the message across and changing how the Lead sees the world or themselves.”

## Forces

_(Optional) The competing pressures the method balances._

| Force | Tension |
|-------|---------|
| A clear boundary for what the pack models ↔ the temptation to explain the psychological mechanism | The method identifies the transition. Section 4 explicitly excludes how the Lead makes the decision, including the marketing funnel and the psychology of choice. Keeping those out of scope takes deliberate effort. |
| Keeping the model lean ↔ the convenience of having an object to work with | Section 5 specifies that the model does not create `ECO.SYS.004-buyer`. The transition is a composite event (`#11 lead.CLAIM` + `#3 payment.PAYMENT`), not a persistent entity. A buyer object would be more convenient for CRM and reporting. |
| A general method ↔ only one verified example | Section 2 defines the input and output for `ECO.SYS.001` in general, but Section 3 gives only one instance-level example. |

## 2. Input and output

- **Input:** A Lead in state 2 (completed first contact). The Lead may also have passed a communication quality check (`ECO.M.024-lead-persona-verification`, `may`).
- **Output:** The instance leaves `ECO.SYS.001` and reaches the “buyer” boundary state. This state is not a separate system in the pack. See “Boundary states” in `ECO.SYS.001-lead.md`.

## 3. Instance-level example (level 1)

The Systematicity Marathon is the first paid step. It starts to change how the Lead sees the world or themselves (head of promotion, system 1). A composite trigger for the automated onboarding sequences implements the method in the Personal Development (LR) domain.

## 4. Out of scope

- The exact decision-making mechanism, including the marketing funnel and the psychology of choice. This falls outside what the pack models and belongs to the head of promotion's operational remit.
- The later transition from “buyer” to “community member.” The separate method `ECO.M.023-buyer-to-member` covers it.
- The bridge to the database, including any future subscriptions or payments table. This belongs to the related work.

## 5. Open questions — resolved on 11 July 2026

The gap matrix (`ECO.MAP.BIND.001-pack-to-db.md`, “Gap Matrix,” item 1) found no separate “buyer” table in Neon that the existing `ECO.SYS.001/002/003` model fails to account for. The database represents the transition as a composite event, `#11 lead.CLAIM` + `#3 payment.PAYMENT(succeeded)`, not as a persistent entity. The model does not add `ECO.SYS.004-buyer`. The method's output remains a named boundary of `ECO.SYS.001`, now with an explicit database equivalent.

## Bias-Annotation (tentative)

Tentative — this card is still a draft and has not yet been calibrated through practice.

| Bias | Direction of distortion |
|------|--------------------------|
| Mistaking the example for the boundary | Readers may take the Systematicity Marathon example in Section 3 as the definition of the method, rather than looking to the general `ECO.SYS.001` boundary in Section 2. |
| Focusing on the implementation instead of the method | The composite event in Section 5 (`payment.PAYMENT succeeded`) can draw attention to database mechanics and away from the question in Sections 1 and 3: what changes in how the Lead sees themselves or the world? The head of promotion focuses on that change. |
| Underestimating what is out of scope | Practitioners may drift back to the psychology of choice even though Section 4 excludes it. It is more engaging and easier to grasp than the formal definition of a boundary state. |

---

> 23 July 2026 — The card moved to the expanded format (Forces + Bias-Annotation). Format reference: `SPF/pack-template/03-methods/_method-card-template.md`.

