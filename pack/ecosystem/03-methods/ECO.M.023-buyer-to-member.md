---
created: 2026-07-10
epistemic_stage: forming
id: ECO.M.023
last_updated: 2026-07-23
related:
  see_also:
  - ECO.M.022
  uses:
  - ECO.SYS.002
  - ECO.SYS.003
s2r_families:
- F1
status: draft
summary: A method for moving from the buyer boundary state to basic membership in
  ECO.SYS.002/003. The club uses this quality gate to distinguish a purchase from
  membership.
type: method
valid_from: 2026-07-10
---

# Method: Buyer → Community Member

## 1. Definition

This method moves a person from the buyer boundary state (the output of `ECO.M.022-lead-to-buyer`) to state 1, basic member. It adds the person to the `ECO.SYS.002-community` aggregate and updates their individual status in `ECO.SYS.003-community-member`.

The method formalizes a distinction: buying a course puts a person in the Buyer state, but it does not make them a Community Member in the active core. The first is a state; the second is a different role. A transition method is needed between the two.

## Forces

_(Optional) What competing pressures does the method balance?_

| Force | Tension |
|-------|---------|
| Automatic bridge ↔ quality gate | §3: Channel 1 (automatic transition after the purchase of a level 3 or higher product) scales without an explicit quality check. Channel 2 (the Introductory Suit Review) deliberately screens entrants, but does not scale to the entire funnel. |
| One method ↔ different transition modes | §5, “Open questions,” leaves this unresolved. One method keeps the two entry channels simple, but grouping them can obscure the difference between the admission criteria: making a purchase versus passing the quality gate. |
| Individual transition ↔ aggregate health | §2, “Input/output,” records the transition of one person. The state of the `ECO.SYS.002` aggregate does not change automatically. It depends on how many transitions accumulate. A successful transition for one person does not guarantee growth in the active core. |

## 2. Input/output

- **Input:** A person in the buyer boundary state (see `ECO.SYS.001-lead.md §Boundary states`).
- **Output:** The person enters state 1 (`ECO.SYS.003-community-member`) and counts toward the `ECO.SYS.002-community` aggregate. The aggregate state does not change automatically; it depends on how many transitions accumulate.

## 3. Two entry channels

1. **Main funnel** — the person transitions automatically after purchasing a level 3 or higher product. For example, a Personal AI Practicum graduate receives a 1–3 month IWE Workshop subscription. This provides an explicit bridge to membership.
2. **Alternative channel — quality gate.** The Introductory Suit Review is a level 4a microproduct. It serves as a quality gate for the Promotion Funnel and offers a route into the Community that bypasses the main funnel. The five systems originally defined for the head of promotion do not explicitly cover it. The proposal is to add it to `ECO.PIPE.001` as a method or operating mode, not as a separate system.

## 4. Out of scope

- Building the active core of `ECO.SYS.002` (states 2–3). This is the aggregate effect of many transitions, not part of the method itself.
- The individual `1→2→3→4` trajectory within `ECO.SYS.003` (mentor → master). It requires separate methods that are not yet formalized.

## 5. Open questions

- Should the automatic bridge and the quality gate be two modes of one method or two separate methods? For now, this card treats them as one method. The distinction remains open and can be revisited at the request of the head of promotion.

## Bias-Annotation (tentative)

_(Optional) Where does the practitioner's attention tend to drift?_

Tentative — the card is still in draft/forming status. Evidence from practice has yet to calibrate it:

| Bias | Direction of distortion |
|------|--------------------------|
| Purchase versus membership | The practitioner focuses on the purchase of a level 3 or higher product because it is easy to record (channel 1, §3). The less visible alternative channel, the Introductory Suit Review quality gate (§3), gets less attention. |
| Individual transition versus aggregate effect | The practitioner focuses on completing one person's transition (the checklist in §2) and pays less attention to whether enough transitions have accumulated to affect `ECO.SYS.002`. The aggregate state (2–3) remains unchecked. |

