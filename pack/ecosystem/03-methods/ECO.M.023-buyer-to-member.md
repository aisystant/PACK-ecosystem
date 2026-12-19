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
summary: Method for moving from the Buyer boundary state to basic membership in ECO.SYS.002/003.
  It provides a club quality gate and distinguishes making a purchase from becoming
  a member.
type: method
valid_from: 2026-07-10
---

# Method: Buyer → Community Member

## 1. Definition

This method moves a person from the Buyer boundary state (the output of `ECO.M.022-lead-to-buyer`) to state 1, Basic Member. It sets the person's status in `ECO.SYS.003-community-member` and counts them in the `ECO.SYS.002-community` Aggregate.

Buying a course makes someone a Buyer. Joining the active core is a separate step in the Community Member role. A purchase records a state, not a role change. Moving from Buyer to Community Member requires an explicit Method.

## Forces

_(Optional) Competing pressures that the Method balances._

| Force | Tension |
|-------|---------|
| Automatic bridge ↔ quality gate | In §3, channel 1 (automatic transition after purchase of a level 3+ product) scales without an explicit quality check. Channel 2 (Introductory Suit Review) uses a deliberately selective quality gate that does not scale to the entire funnel. |
| One Method ↔ different transition modes | §5 leaves this question open. Treating the two entry channels as one Method keeps it simple but can obscure the difference between the acceptance criteria: making a purchase versus passing the quality gate. |
| Individual transition ↔ Aggregate health | As §2 explains, the Method records one person's transition. The state of the `ECO.SYS.002` Aggregate changes only as transitions accumulate. A successful transition for one person does not guarantee growth of the active core. |

## 2. Input/Output

- **Input:** A person in the Buyer boundary state (see `ECO.SYS.001-lead.md §Boundary states`).
- **Output:** The person reaches state 1 in `ECO.SYS.003-community-member` and counts toward the `ECO.SYS.002-community` Aggregate. The Aggregate does not change state automatically. Its state depends on how many transitions accumulate.

## 3. Two Entry Channels

1. **Main funnel** — automatic transition after purchase of a level 3+ product. For example, a graduate of the Personal AI Practicum receives a one- to three-month IWE Workshop subscription. This makes the bridge explicit.
2. **Alternative channel — quality gate.** The Introductory Suit Review is a micro-product at level 4a. It serves as a quality gate for the Promotion Funnel and gives people a way to enter the Community without going through the main funnel. The original five Systems do not explicitly cover it. The proposal is to add it to `ECO.PIPE.001` as a Method or mode, not as a separate System.

## 4. Out of Scope

- Forming the active core of `ECO.SYS.002` (states 2–3). This is the cumulative effect of many transitions, not the result of a single application of the Method.
- The individual Trajectory `1→2→3→4` within `ECO.SYS.003` (Mentor → Master). This requires separate Methods that are not yet formalized.

## 5. Open Questions

- Should the automatic bridge and the quality gate remain two modes of one Method or become two separate Methods? For now, this card treats them as one Method. The decision remains open.

## Bias-Annotation (tentative)

_(Optional) Where the Practitioner's attention tends to drift._

This card is a draft. Practice has not yet validated these observations:

| Bias | Direction of distortion |
|------|--------------------------|
| Purchase versus membership | The Practitioner focuses on an event that is easy to record, the purchase of a level 3+ product (channel 1, §3), and overlooks the less visible alternative channel, the Introductory Suit Review quality gate (§3). |
| Individual transition versus Aggregate effect | The Practitioner checks off one person's transition (§2) but does not check whether enough transitions have accumulated to change the state of `ECO.SYS.002`. The Aggregate's progression to states 2–3 remains unverified. |

