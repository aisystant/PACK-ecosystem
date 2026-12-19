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
summary: Method for moving a Lead from the “completed first contact” state to the
  “buyer” boundary state, when the Lead’s view of the world or of themselves changes
  (System 1)
type: method
valid_from: 2026-07-10
---

# Method: Lead → Buyer

## 1. Definition

This Method moves a Lead (`ECO.SYS.001`, state 2, “completed first contact or diagnostic assessment”) to the “buyer” boundary state. This is the point at which the Lead exits the system by deciding to buy or join. The Method focuses on communicating the offer and changing how the Lead sees the world or themselves.

## Forces

_(Optional) The competing pressures this Method balances._

| Force | Tension |
|-------|---------|
| Clear limits on what the Pack models ↔ the temptation to explain the psychological mechanism | The Method identifies the transition point. §4 explicitly excludes the mechanism behind the decision, including the marketing funnel and the psychology of choice. Maintaining that distinction takes deliberate effort. |
| A lean model with no extra entity ↔ the operational convenience of a buyer object | As §5 explains, the Pack does not define `ECO.SYS.004-buyer`. The transition is a composite event (`#11 lead.CLAIM` + `#3 payment.PAYMENT`), not a persistent entity. A buyer object would, however, be convenient for CRM and reporting. |
| A broadly applicable Method ↔ only one verified example | §2 defines the input and output in terms of `ECO.SYS.001`, but §3 gives only one instance-level example. |

## 2. Input and output

- **Input:** A Lead in state 2 (completed first contact). The Lead may also have passed the communication quality check (`ECO.M.024-lead-persona-verification`, `may`).
- **Output:** The instance exits `ECO.SYS.001` at the “buyer” boundary state. The Pack does not model the buyer as a separate System. See `ECO.SYS.001-lead.md §Boundary states`.

## 3. Instance-level example (level 1)

The Systematic Practice Marathon is the first paid step. It starts to change how the Lead sees the world or themselves (System 1). In the Personal Development domain, a composite trigger for the automated Onboarding sequences implements this Method.

## 4. What it does not cover

- The exact mechanism behind the Lead’s decision, including the marketing funnel and the psychology of choice. These are operational concerns outside the scope of the Pack model.
- The next transition, “buyer → Community Member.” A separate Method covers it: `ECO.M.023-buyer-to-member`.
- A database bridge to a subscription or payment table, if such a table is added.

## 5. Open questions — resolved on 11 July 2026

The Gap Matrix (`ECO.MAP.BIND.001-pack-to-db.md`, §Gap Matrix, item 1) found no separate buyer table in Neon outside the existing `ECO.SYS.001/002/003` model. The database represents the transition as a composite event, `#11 lead.CLAIM` + `#3 payment.PAYMENT(succeeded)`, rather than as a persistent entity. The Pack does not define `ECO.SYS.004-buyer`. The Method still ends at the named boundary of `ECO.SYS.001`, which now has an explicit database equivalent.

## Bias-Annotation (tentative)

Tentative — this card is still a draft. Practice has not yet validated it.

| Bias | Direction of distortion |
|------|--------------------------|
| Treating the example as the boundary | Readers may take the specific example in §3 as the definition of the Method and overlook the general boundary of `ECO.SYS.001` in §2. They may read the Method as the Systematic Practice Marathon rather than as a general pattern. |
| Focusing on implementation instead of the Method | The composite event in §5 (`payment.PAYMENT succeeded`) can draw attention to database mechanics and away from the question in §1 and §3: what changes in how the Lead sees themselves or the world? |
| Overlooking what the Method does not cover | Practitioners may bring the psychology of choice back into scope despite its explicit exclusion in §4. It can be more engaging and easier to grasp than a formal boundary state. |

---

> Card format reference: `SPF/pack-template/03-methods/_method-card-template.md`.

