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
summary: A Method for moving from the 'Buyer' boundary state to basic membership in
  ECO.SYS.002/003. The club's quality gate distinguishes buying a product from becoming
  a member.
type: method
valid_from: 2026-07-10
---

# Method: Buyer → Community Member

## 1. Definition

This Method moves an instance from the 'Buyer' boundary state (the output of `ECO.M.022-lead-to-buyer`) to state 1, 'Basic Member'. It adds the instance to the `ECO.SYS.002-community` Aggregate and sets its individual status in `ECO.SYS.003-community-member`.

Buying a course puts someone in the Buyer state. Joining the active core means taking on a different Role: Community Member. This Method defines the transition between them.

## Forces

_(Optional) The competing pressures this Method balances._

| Force | Tension |
|-------|---------|
| Automatic bridge ↔ quality gate | §3: Channel 1 (automatic transition after purchase of a level 3+ product) scales without an explicit quality check. Channel 2 (the 'Introductory Suit Review' quality gate) is deliberately selective and does not scale to the entire funnel. |
| One Method ↔ different transition modes | §5, 'Open Questions', leaves this unresolved: one Method covers both entry channels for simplicity, but combining them may obscure the difference between the acceptance criteria for buying a product and passing the quality gate. |
| Individual transition ↔ Aggregate health | §2, 'Output': the Method records one person's transition. The state of `ECO.SYS.002` changes only as transitions accumulate. A successful transition for one person does not guarantee growth in the active core. |

## 2. Input/Output

- **Input:** An instance in the 'Buyer' boundary state (see `ECO.SYS.001-lead.md §Boundary states`).
- **Output:** The instance reaches state 1 (`ECO.SYS.003-community-member`) and counts toward the `ECO.SYS.002-community` Aggregate. The Aggregate does not change state automatically. Its state depends on how many transitions accumulate.

## 3. Two Entry Channels

1. **Main funnel** — the transition happens automatically after purchase of a level 3+ product. For example, a graduate of the Personal AI Workshop receives a 1–3 month subscription to the IWE Workshop. This provides an explicit bridge to membership.
2. **Alternative channel — quality gate.** The 'Introductory Suit Review' microproduct (level 4a) serves as a quality gate for the Promotion Funnel and offers a way to join the Community outside the main funnel. The original five Systems do not explicitly cover it. The proposal is to add it to the Promotion Funnel (`ECO.PIPE.001`) as a Method or transition mode, not as a separate System.

## 4. Out of Scope

- Formation of the active core in `ECO.SYS.002` (states 2–3). This is an Aggregate effect of many transitions, not part of the Method itself.
- The individual Trajectory `1→2→3→4` within `ECO.SYS.003` (Mentor → Master). Separate Methods cover this Trajectory, but they are not yet formalized.

## 5. Open Questions

- Should the automatic bridge and the quality gate remain two modes of one Method or become separate Methods? For now, this card treats them as one Method. The maintainers of this pack can revisit the distinction when more detail is needed.

## Bias-Annotation (tentative)

_(Optional) Where the Practitioner's attention tends to drift._

Tentative — the card is still a draft and has not yet been calibrated through Practice:

| Bias | Direction of distortion |
|------|--------------------------|
| Purchase vs membership | The Practitioner focuses on the easy-to-record purchase of a level 3+ product (channel 1, §3) and pays less attention to the alternative channel: the Introductory Suit Review quality gate (§3). |
| Individual transition vs Aggregate effect | The Practitioner focuses on completing one transition (the §2 checklist) and may overlook whether enough transitions have accumulated to affect `ECO.SYS.002`. The Practitioner does not check whether the Aggregate has reached state 2 or 3. |

---

> Card format reference: `SPF/pack-template/03-methods/_method-card-template.md`.

