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
summary: Method for moving from the 'buyer' boundary state to basic membership in
  ECO.SYS.002/003. The club's quality gate distinguishes a purchase from membership.
type: method
valid_from: 2026-07-10
---

# Method: Buyer → Community Member

## 1. Definition

This method moves a person from the 'buyer' boundary state (the output of `ECO.M.022-lead-to-buyer`) to state 1, 'basic member'. The person joins the `ECO.SYS.002-community` Aggregate and gains basic member status in `ECO.SYS.003-community-member` at the same time.

The method formalizes a key Distinction: buying a course (Buyer) is not the same as joining the active core (Community Member). The first is a state. The second is a different Role. Moving from one to the other requires a method.

## Forces

_(Optional) The competing pressures this method balances._

| Force | Tension |
|-------|---------|
| Automatic bridge ↔ quality gate | In §3, channel 1 scales by moving people automatically after they buy a level 3+ product, without an explicit quality check. Channel 2 (the Introductory Suit Review) applies a deliberately selective quality gate that does not scale to the entire funnel. |
| One method ↔ different transition modes | As §5 notes, the two entry channels share one method for simplicity. This can obscure the difference between buying a product and passing the quality gate as criteria for admission. |
| Individual transition ↔ Aggregate health | As §2 notes, the method records one person's transition. The state of the `ECO.SYS.002` Aggregate does not change automatically. It depends on how many transitions accumulate. A successful transition for one person does not guarantee growth of the active core. |

## 2. Input/Output

- **Input:** A person in the 'buyer' boundary state (see `ECO.SYS.001-lead.md §Boundary states`).
- **Output:** A person in state 1 (`ECO.SYS.003-community-member`) who also counts toward the `ECO.SYS.002-community` Aggregate. The state of the Aggregate does not change automatically. It depends on how many transitions accumulate.

## 3. Two entry channels

1. **Main funnel** — a person transitions automatically after buying a level 3+ product. For example, a graduate of the Personal AI Workshop receives a 1–3 month subscription to the Community of Engineer-Managers. This creates an explicit bridge.
2. **Alternative channel — quality gate.** The Introductory Suit Review is a level 4a micro-product. It acts as a quality gate for the advancement funnel and offers a way to join the community without going through the main funnel. Alyona's original five Systems do not explicitly cover it. The proposal is to add it to `ECO.PIPE.001` as a Method or mode, not as a separate System.

## 4. Out of scope

- Formation of the `ECO.SYS.002` active core (states 2–3). The core forms as many transitions accumulate, not as a direct result of any one transition.
- The individual Trajectory `1→2→3→4` within `ECO.SYS.003` (Mentor → Master). This Trajectory requires separate Methods that are not yet formalized.

## 5. Open questions

- Should the automatic bridge and the quality gate remain two modes of one Method or become two separate Methods? For now, this card treats them as one Method. Revisit the decision later or at Alyona's request.

## Bias-Annotation (tentative)

_(Optional) Where the Practitioner's attention tends to drift._

This card is still a Draft. Practice has not yet calibrated these observations:

| Bias | Direction of distortion |
|------|--------------------------|
| Purchase versus membership | The Practitioner's attention shifts toward the purchase of a level 3+ product, an event that is easy to record (channel 1, §3). The less visible alternative channel, the Introductory Suit Review quality gate (§3), receives less attention. |
| Individual transition versus Aggregate effect | Attention shifts toward completing the transition for one person (the checklist in §2). The Practitioner pays less attention to whether transitions add up to a meaningful change in `ECO.SYS.002` and leaves the Aggregate's state (2–3) unverified. |

---

> 2026-07-23 — Migration to the expanded card format (Forces + Bias-Annotation). Reference Template: `SPF/pack-template/03-methods/_method-card-template.md`.

