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
summary: Method for moving a Lead from the "completed first contact" state to the
  "buyer" boundary state, when the Lead's view of the world or of themselves changes
  (Alyona, System 1)
type: method
valid_from: 2026-07-10
---

# Method: Lead → Buyer

## 1. Definition

This Method moves a Lead (`ECO.SYS.001`, state 2, "completed first contact or diagnosis") to the "buyer" boundary state. This is the exit point from the Lead System. Alyona describes it as "methods for getting the message across and changing how the Lead sees the world or themselves." At this point, the Lead decides to buy or join.

## Forces

_(Optional) What competing pressures does the Method balance?_

| Force | Tension |
|-------|---------|
| A clear boundary for Pack typing ↔ the temptation to describe the psychological mechanism | The Method defines the transition point. §4, "Out of scope," explicitly excludes the decision-making mechanism (the marketing funnel and the psychology of choice). Maintaining this boundary takes deliberate effort. |
| A lean model that avoids unnecessary entities ↔ the operational convenience of having an object | As §5 explains, the model does not create `ECO.SYS.004-buyer`. It represents the transition as a composite event (`#11 lead.CLAIM` + `#3 payment.PAYMENT`), not a persistent entity. Practitioners, however, may find a buyer object more convenient for CRM and reporting. |
| A general Method definition ↔ only one verified precedent | The Input and Output (§2) use the general `ECO.SYS.001` definition, but §3 contains only one instance-level example. |

## 2. Input and Output

- **Input:** A Lead in state 2 (completed first contact). The Lead may also have passed the communication quality check (`ECO.M.024-lead-persona-verification`, `may`).
- **Output:** The instance leaves `ECO.SYS.001` and enters the "buyer" boundary state. This is not a separate Pack System (see `ECO.SYS.001-lead.md §Boundary states`).

## 3. Instance-Level Example (Level 1)

The Systematicity Marathon is the first paid step. As Alyona puts it, it "starts to change how the Lead sees the world or themselves" (System 1). The composite trigger for the automated Onboarding sequences implements this Method in the Personal Development Domain.

## 4. Out of Scope

- The exact decision-making mechanism (the marketing funnel and the psychology of choice). This falls outside Pack typing and belongs to Alyona's operational work.
- The next transition, "buyer → community member." A separate Method covers it: `ECO.M.023-buyer-to-member`.
- A bridge to the database if it gains a subscriptions or payments table.

## 5. Open Questions — Resolved (2026-07-11)

Item 1 of the Gap Matrix in `ECO.MAP.BIND.001-pack-to-db.md` identifies no buyer table in Neon that falls outside the existing `ECO.SYS.001/002/003` model. The database represents the transition as a composite event, `#11 lead.CLAIM` + `#3 payment.PAYMENT(succeeded)`, not as a persistent entity. The model does not create `ECO.SYS.004-buyer`. The Method's Output remains a named boundary of `ECO.SYS.001`, now with an explicit database equivalent.

## Bias-Annotation (tentative)

Tentative — the card is in draft/forming status and still needs calibration in practice.

| Bias | Direction of distortion |
|------|--------------------------|
| Precedent instead of boundary | Readers may treat the specific example in §3 as the definition rather than focus on the general boundary of `ECO.SYS.001` (§2). They may mistake the Method for the Systematicity Marathon rather than see it as a general pattern. |
| Technical implementation instead of what the Method describes | The composite event in §5 (`payment.PAYMENT succeeded`) can draw attention to database mechanics and away from Alyona's question in §1 and §3: what changes in how the Lead sees themselves or the world? |
| Practitioners give too little weight to "Out of scope" | The psychology of choice can creep back into focus despite its explicit exclusion in §4. Practitioners may find it more interesting and easier to grasp than a formally defined boundary state. |

---

> 2026-07-23 — Migration to the expanded card format (Forces + Bias-Annotation). Reference Template: `SPF/pack-template/03-methods/_method-card-template.md`.

