---
created: 2026-07-10
epistemic_stage: forming
id: ECO.M.024
last_updated: 2026-12-30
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

# Method: Communication Verification with the Lead Skeptic Persona Bank

## 1. Definition

This method tests Promotion Funnel materials for a Lead before publication or delivery: posts, emails, slides, and 1:1 messages from mentors. It runs the text past named archetypes that represent objections real Leads raise. Each persona has a profile, hidden assumptions, and a rejection trigger. Each persona either finds the text convincing or identifies exactly what would put them off.

**The method formalizes an existing practice.** The first run used six persona agents to map objections for the second wave of the Marathon. It found 40 wording defects in one session.

## Forces

_(Optional) The competing pressures the method balances._

| Force | Tension |
|-------|---------|
| Broad adoption (`may` mode) ↔ strict enforcement | §4, “Application mode”: `may` means the review is recommended, not required. This makes it easy to use without delaying publication, but authors do not have to fix the issues it finds, even when a single run finds 40 defects. |
| One method ↔ communication-specific needs | §3: One method uses different templates for each communication type (post/email/1:1). This keeps the method simple, but a post and a mentor's 1:1 message reach the Lead at different funnel states (§5). |
| Persona bank as input ↔ persona bank as ontology | §2: The bank is a method input, not a state of `ECO.SYS.001`. It is still tempting to model a persona as an attribute of the Lead. |

## 2. Method parameter: persona bank

The skeptic persona bank (`DS-ecosystem-development/A.Systems-Builder/A1.Teams-and-Communities/A1.1.Meaning/1.1.4. User-Research/Bank person-skeptikov/personas.md`) is **an input parameter of this method**, not a state of `ECO.SYS.001-lead`. The profiles classify the method's inputs. They do not define the Lead system's ontology.

**Permanent location of the bank** — `DS-ecosystem-development/.../1.1.4. User-Research/Bank person-skeptikov/`. The bank moved there on 11 July 2026. See the adjacent README.md for instructions on using it. The bank contains operational data (token-level), not pack content. `PACK-ecosystem` contains only the method.

## 3. Second parameter: communication type

Use one method with a different review template for each communication type (post / email / 1:1 message). `ECO.SC.003` does not call for a separate method for each channel.

## 4. Application mode

`may` — the review is recommended. It is not a blocking gate (see `ECO.SC.003 §Communication quality control`). Skipping the review does not block publication. The findings are recommendations for the author, not contractual requirements.

## 5. Where the method applies in ECO.SYS.001

The method applies to materials for all transitions in `ECO.PIPE.001`, including states 1–3, when the person is not yet a Lead. It is especially useful for the transition to the first version (Lead state 1→2) and the transition to buyer (`ECO.M.022`). Apply it to the material **before sending it**, not to the state transition itself.

## 6. Use cases

See `ECO.SC.003 §Use cases` (head of promotion before publication / content author agent / Marathon mentor in a 1:1 exchange). The same use cases apply to this method.

## 7. Out of scope

- Populating and updating the persona bank itself (see `personas.md §How to populate the bank`). This is an operational practice outside the scope of this pack method.
- Setting policy on where and when the review is mandatory. The pilot decided separately that the review is required “before publishing ANY Promotion Funnel material.” That policy is not part of the method definition.

## Bias-Annotation (tentative)

_(Optional) Where the practitioner's attention tends to drift._

Tentative — this card is still in draft/forming status. Practice has not yet calibrated it:

| Bias | Direction of distortion |
|------|--------------------------|
| Running the review vs. fixing the issues | In `may` mode (§4), practitioners tend to focus on whether the text went through the persona bank and overlook whether the author acted on the recommendations. The method can uncover 40 defects in one run, but it does not guarantee that anyone fixes them. |
| Persona bank as data vs. persona bank as a system | Practitioners tend to treat personas as attributes of the Lead, even though §2 defines the bank as a method input: operational data outside the pack. |

---

> On 23 July 2026, the card moved to the expanded format (Forces + Bias-Annotation). Format reference: `SPF/pack-template/03-methods/_method-card-template.md`.

