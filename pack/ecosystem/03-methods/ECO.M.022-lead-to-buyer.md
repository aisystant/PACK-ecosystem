---
created: 2026-07-10
epistemic_stage: forming
id: ECO.M.022
last_updated: 2026-12-30
related:
  see_also:
  - ECO.M.023
  uses:
  - ECO.SYS.001
s2r_families:
- F1
status: draft
summary: Method for moving a Lead to the 'buyer' boundary state (the first real payment),
  when the Lead's view of the world or of themselves changes (head of promotion, system
  1)
type: method
valid_from: 2026-07-10
---

# Method: Lead → Buyer

## 1. Definition

This method moves a Lead (`ECO.SYS.001`, usually in state 2, "tried it") to the "buyer" boundary state, the point at which the instance leaves the Lead system. The head of promotion describes this transition as "methods for getting the message across and changing how the Lead sees the world or themselves." The transition is complete when someone makes the first real payment for the Lead.

## Forces

_(Optional) The competing pressures the method balances._

| Force | Tension |
|-------|---------|
| Explicit boundary of the pack's type model ↔ temptation to explain the psychological mechanism | The method defines the transition point. Section 4, "Out of scope," explicitly excludes how the Lead makes the decision (the marketing funnel and the psychology of choice). Keeping that boundary clear takes deliberate effort. |
| Keeping the model lean ↔ convenience of having an object to work with | Section 5 specifies that the model does not add `ECO.SYS.004-buyer`. The transition is a composite event (`#11 lead.CLAIM` + `#3 payment.PAYMENT`), not a persistent entity. A buyer object would be more convenient for practitioners working with CRM and reporting. |
| General method definition ↔ only one verified example | Section 2 defines the input and output in terms of `ECO.SYS.001`, but section 3 has only one verified instance-level example. |

## 2. Input/output

- **Input:** A Lead in state 2, "tried it." An experienced person can come directly from state 1. The Lead may optionally pass the communication quality check (`ECO.M.024-lead-persona-verification`, `may`).
- **Output:** The instance leaves `ECO.SYS.001` and enters the "buyer" boundary state. This is not a separate system in the pack (see `ECO.SYS.001-lead.md §Boundary states`).

## 3. Instance-level example (level 1)

The Systematic Practice Marathon is one way a Lead makes a first payment. It "starts to change how the Lead sees the world or themselves" (head of promotion, system 1). In the Personal Development (LR) domain, a composite trigger for automated onboarding sequences is one concrete way to implement this method.

## 4. Out of scope

- How the Lead makes the decision (the marketing funnel and the psychology of choice). This falls outside the pack's type model and belongs to the head of promotion's operational domain.
- The later transition from buyer to Community Member. It has a separate method, `ECO.M.023-buyer-to-member`.
- A bridge to a dedicated subscription or payment table in the database, if one is added.

## 5. Open questions — resolved on 11 July 2026

The gap matrix (`ECO.MAP.BIND.001-pack-to-db.md`, section "Gap Matrix," item 1) found no separate buyer table in Neon that falls outside the existing `ECO.SYS.001/002/003` model. The database represents the transition as a composite event, `#11 lead.CLAIM` + `#3 payment.PAYMENT(succeeded)`, rather than as a persistent entity. A 1-ruble test payment does not count. The model does not add `ECO.SYS.004-buyer`. The method's output remains a named boundary of `ECO.SYS.001` and now has an explicit database equivalent.

## Bias-Annotation (tentative)

Tentative — the card is in draft/forming status. Practice has not yet calibrated it.

| Bias | Direction of distortion |
|------|--------------------------|
| Treating the example as the definition | Readers may take the specific example in section 3 as the definition and overlook the general boundary of `ECO.SYS.001` in section 2. They may read the method as the Systematic Practice Marathon rather than as a general pattern. |
| Focusing on implementation instead of the method | The composite event in section 5 (`payment.PAYMENT succeeded`) can draw attention to database mechanics and away from the question in sections 1 and 3: what changes in how the Lead sees the world or themselves? |
| Overlooking what is out of scope | Practitioners may focus on the psychology of choice even though section 4 excludes it. It is more interesting and easier to grasp than the formal definition of the boundary state. |

---

> Format reference: `SPF/pack-template/03-methods/_method-card-template.md`.

