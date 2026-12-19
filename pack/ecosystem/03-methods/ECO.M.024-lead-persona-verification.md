---
created: 2026-07-10
epistemic_stage: forming
id: ECO.M.024
last_updated: 2026-07-23
related:
  see_also:
  - ECO.M.022
  uses:
  - ECO.SYS.001
s2r_families:
- F1
status: draft
summary: Adversarial review of Promotion Funnel materials using the Lead skeptic persona
  bank before publication. This is a communication quality check, not a gate.
type: method
valid_from: 2026-07-10
---

# Method: Communication Verification Using the Lead Skeptic Persona Bank

## 1. Definition

This method uses adversarial review to check Promotion Funnel materials aimed at a Lead before publication. It covers posts, emails, slides, and 1:1 messages from Mentors. Review the text from the perspective of named personas that represent objections real Leads raise. Each persona has a profile, hidden assumptions, and a rejection trigger. Each persona either finds the text convincing or identifies exactly what would put them off.

**The method formalizes an established practice.** In one review, six agents acting as personas identified 40 wording defects.

## Forces

_(Optional) The competing pressures the method balances._

| Force | Tension |
|-------|---------|
| Broad adoption (`may` mode) ↔ strict enforcement | §4, “When to use the method”: `may` means the review is recommended and does not block publication. This makes the review easier to adopt, but authors do not have to fix the defects it finds. |
| Shared method ↔ needs of each communication type | §3: One method uses different templates for posts, emails, and 1:1 messages. A shared method reduces duplication, but a post and a Mentor’s 1:1 message reach the Lead at different stages of the funnel (§5). |
| Persona bank as Input ↔ persona bank as Ontology | §2: The bank is an Input to the method, not a state of `ECO.SYS.001`. It is still tempting to model a persona as an attribute of the Lead. |

## 2. Method parameter: persona bank

The skeptic persona bank (`DS-ecosystem-development/A.Systems-Builder/A1.Teams-and-Communities/A1.1.Meaning/1.1.4. User-Research/Bank person-skeptikov/personas.md`) is an **Input to this method**, not a state of `ECO.SYS.001-lead`. The profiles form a taxonomy of Inputs, not an Ontology of the Lead system.

**The bank lives in** `DS-ecosystem-development/.../1.1.4. User-Research/Bank person-skeptikov/`. See the adjacent `README.md` for instructions on using it. The bank is operational data (token-level), not Pack content. `PACK-ecosystem` contains only the method.

## 3. Second parameter: communication type

Use one method with a separate review template for each communication type (post / email / 1:1 message). `ECO.SC.003` does not call for separate methods by channel.

## 4. When to use the method

`may` means the review is recommended, not a blocking gate (see `ECO.SC.003`, “Communication quality check”). Skipping the review does not block publication. The findings are recommendations for the author, not a contract.

## 5. Where the method applies in ECO.SYS.001

Communication with the Lead is critical at two transitions: `cold → first contact completed` (state 1→2) and `2 → buyer` (`ECO.M.022`). Apply the method to the material **before** sending it, not to the state transition itself.

## 6. Use cases

See “Use cases” in `ECO.SC.003`: the head of promotion before publication, a content-authoring agent, and a Marathon Mentor writing a 1:1 message. The same use cases apply to this method.

## 7. Out of scope

- Adding to and updating the persona bank. See “How to add personas” in `personas.md`. This is an operational practice, not part of the Pack method.
- Setting policy on where and when reviews are mandatory. The pilot decided separately to require a review “before publishing **any** Promotion Funnel material.” That requirement is not part of the method definition.

## Bias-Annotation (tentative)

_(Optional) Where the Practitioner’s attention tends to drift._

Tentative: the card is in draft/forming status, and the biases are not yet calibrated in practice.

| Bias | Direction of distortion |
|------|--------------------------|
| Review completed vs. findings addressed | In `may` mode (§4), attention shifts to whether the text went through the persona bank and away from whether the author acted on the recommendations. The method does not guarantee that authors fix the defects it finds. |
| Persona bank as data vs. persona bank as a System | The Practitioner may treat personas as attributes of the Lead. But the bank is an Input to the method (§2): it is operational data outside the Pack. |

