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
summary: Adversarial review of Promotion Funnel materials against a Lead skeptic persona
  bank before publication. This is a communication quality check, not a gate.
type: method
valid_from: 2026-07-10
---

# Method: Communication Verification with a Lead Skeptic Persona Bank

## 1. Definition

Use this method to review Promotion Funnel materials before publishing or sending them to a Lead. It applies to posts, emails, slides, and one-to-one messages from Mentors. Test the text against named personas that represent real Lead objections. Each persona has a profile, hidden assumptions, and a rejection trigger. It either finds the text convincing or identifies exactly what would put it off.

**The method formalizes an existing practice.** An initial run with six persona agents identified 40 wording defects.

## Forces

_(Optional) The competing pressures this method balances._

| Force | Tension |
|-------|---------|
| Breadth of use (`may` mode) ↔ gate strictness | Section 4 recommends the review without making it mandatory. This keeps publication moving, but authors do not have to fix the defects the review finds. |
| Shared method ↔ communication-specific needs | Section 3 uses one method with different templates for posts, emails, and one-to-one messages. This avoids duplicating the method, but a post and a Mentor's one-to-one message reach the Lead at different Funnel states (Section 5). |
| Persona bank as Input ↔ persona bank as Ontology | Section 2 defines the bank as a method Input, not as part of the state of `ECO.SYS.001`. It is easy to mistake a test persona for an attribute of the Lead. |

## 2. Method parameter: persona bank

The Lead skeptic persona bank (`DS-ecosystem-development/A.Systems-Builder/A1.Teams-and-Communities/A1.1.Meaning/1.1.4. User-Research/Bank person-skeptikov/personas.md`) is **an Input parameter for this method**, not a state of `ECO.SYS.001-lead`. The profiles classify method Inputs. They do not define the Ontology of the Lead system.

**Permanent home of the bank:** `DS-ecosystem-development/.../1.1.4. User-Research/Bank person-skeptikov/`. The adjacent `README.md` explains how to use it. The bank contains operational data (token-level), not Pack content. PACK-ecosystem contains only the method.

## 3. Second parameter: communication type

Use one method with a template for each communication type: post, email, or one-to-one message. `ECO.SC.003` does not require a separate method for each channel.

## 4. Usage mode

`may` means the review is recommended, not a blocking gate (see `ECO.SC.003`, Communication Quality Control). Skipping the review does not block publication. The findings are recommendations for the author, not a contract.

## 5. Where the method applies in ECO.SYS.001

Communication with the Lead is critical at two transitions: `cold → first contact completed` (state 1 → 2) and `2 → buyer` (`ECO.M.022`). Apply the method to the material **before sending it**, not to the state transition itself.

## 6. Use cases

See `ECO.SC.003`, Use Cases. The same cases apply here: the head of promotion reviews material before publication, a content authoring agent reviews its draft, or a Marathon Mentor reviews a one-to-one message.

## 7. Out of scope

- Populating and updating the persona bank. The How to Populate section of `personas.md` describes this operational practice. It is not part of the Pack method.
- Setting policy on when the review is mandatory. The pilot separately decided to require a review before publishing **any** Promotion Funnel material. That policy is not part of the method definition.

## Bias-Annotation (tentative)

_(Optional) Where the practitioner's attention tends to drift._

This card is still a draft. Practice has not yet validated these observations.

| Bias | Direction of distortion |
|------|--------------------------|
| Completing the review vs fixing the findings | In `may` mode (Section 4), practitioners can focus on whether they ran the text through the bank and overlook whether anyone acted on the findings. The method does not guarantee that authors fix the defects it identifies. |
| Persona bank as data vs persona bank as a system | Practitioners can start treating personas as attributes of the Lead. Section 2 defines the bank as a method Input that contains operational data outside the Pack. |

