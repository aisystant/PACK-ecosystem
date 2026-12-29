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
summary: Adversarial review of Promotion Funnel materials through the Skeptical Lead
  Persona Bank before publication — communication quality control, not a gate
type: method
valid_from: 2026-07-10
---

# Method: Communication Verification via the Skeptical Lead Persona Bank

## 1. Definition

This method uses adversarial review to check Promotion Funnel materials aimed at a Lead before publication. These materials include posts, emails, slides, and one-to-one messages from mentors. The method tests the text against named archetypes based on objections from real Leads. Each archetype includes a profile, hidden assumptions, and a rejection trigger. Each persona either finds the text convincing or identifies exactly what would put them off.

**The method formalizes an existing practice.** The first run used six persona agents and found 40 wording defects.

## Forces

_(Optional) What competing pressures does the method balance?_

| Force | Tension |
|-------|---------|
| Breadth of use (`may` mode) ↔ gate strictness | In §4, “Application Mode,” `may` means the review is recommended, not required. The review does not hold up publication, but authors do not have to fix the defects it finds, even when a single run finds 40. |
| Shared method ↔ needs of each communication type | In §3, one method uses different templates for posts, emails, and one-to-one messages. A shared method is simpler to maintain, but a post and a mentor’s one-to-one message reach the Lead at different funnel states (§5). |
| Persona bank as input ↔ persona bank as ontology | In §2, the bank is an input to the method, not a state of `ECO.SYS.001`. It is still easy to mistake a persona for an attribute of the Lead. |

## 2. Method Parameter: Persona Bank

The Skeptical Lead Persona Bank (`DS-ecosystem-development/A.Systems-Builder/A1.Teams-and-Communities/A1.1.Meaning/1.1.4. User-Research/Bank person-skeptikov/personas.md`) is **an input to this method**, not a state of `ECO.SYS.001-lead`. The profiles classify inputs to the method. They do not define the ontology of the Lead system.

**Permanent location of the bank:** `DS-ecosystem-development/.../1.1.4. User-Research/Bank person-skeptikov/`. The `README.md` next to the bank explains how to use it. The bank contains operational data (token-level), not pack content. `PACK-ecosystem` contains only the method.

## 3. Second Parameter: Communication Type

Use one method with a review template for each communication type: post, email, or one-to-one message. `ECO.SC.003` specifies that separate methods for each channel are not justified.

## 4. Application Mode

`may` means the review is recommended and does not block publication (see `ECO.SC.003 § Communication Quality Control`). Authors can publish without running the review. The findings are recommendations for the author, not a contract.

## 5. Where the Method Applies in ECO.SYS.001

Communication with the Lead is critical at two transitions: `cold → first contact completed` (state 1→2) and `2 → buyer` (`ECO.M.022`). Apply the method to the material **before** sending it, not to the state transition itself.

## 6. Use Cases

The same use cases apply as in `ECO.SC.003 § Use Cases`: the head of promotion reviews material before publication, a content authoring agent reviews its content, or a Marathon mentor reviews a one-to-one message.

## 7. Out of Scope

- Adding and updating personas in the bank. This is an operational practice, not part of this pack method. See `personas.md § How to Add Personas`.
- Setting policy on where and when a review is mandatory. The pilot decided separately that every Promotion Funnel material requires a review before publication. That requirement is not part of the method definition.

## Bias-Annotation (tentative)

_(Optional) Where the practitioner’s attention tends to drift._

These observations are tentative. The method card is still in `draft/forming` status, and the observations are not yet calibrated against practice:

| Bias | Direction of distortion |
|------|--------------------------|
| Running the review vs. fixing the findings | In `may` mode (§4), practitioners can focus on whether they ran the text through the persona bank and overlook whether anyone acted on the recommendations. The method does not ensure that authors fix the defects it finds, even when a single run finds 40. |
| Persona bank as data vs. persona bank as a system | Practitioners can treat personas as attributes of the Lead, even though §2 defines the bank as an input to the method: operational data that stays outside the pack. |

