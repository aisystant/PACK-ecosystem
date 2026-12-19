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
summary: Adversarial review of Promotion Funnel materials using the Lead Skeptic Persona
  Bank before publication — a communication quality check, not a gate
type: method
valid_from: 2026-07-10
---

# Method: Communication Verification Using the Lead Skeptic Persona Bank

## 1. Definition

This method tests Promotion Funnel materials for the Lead before publication. It covers posts, emails, slides, and 1:1 messages from Mentors. It runs the text past named archetypes based on objections from real leads. Each archetype includes a profile, hidden assumptions, and a rejection trigger. Each Persona either finds the text convincing or identifies exactly what would put the Lead off.

**Formalizes an existing Practice** — the first run used six Persona agents to map objections for the second wave of the Marathon and found 40 actual wording defects.

## Forces

_(Optional) The competing pressures this Method balances._

| Force | Tension |
|-------|---------|
| Broad use (`may` mode) ↔ strict enforcement | §4, “Usage Mode”: `may` makes the review recommended, not mandatory. This makes the Method easy to apply without delaying publication, but authors do not have to fix the findings, even when one run finds 40 defects. |
| Shared Method ↔ communication-specific needs | §3: One Method uses different Templates for posts, emails, and 1:1 messages. This keeps the Method simple, but a post and a 1:1 message from a Mentor reach the Lead at different points in the funnel (§5). |
| Persona bank as input ↔ persona bank as Ontology | §2 defines the bank as an input to the Method, not as part of the state of `ECO.SYS.001`. It is still tempting to model a Persona as an attribute of the Lead. |

## 2. Method Parameter: Persona Bank

The Skeptic Persona Bank (`DS-ecosystem-development/A.Systems-Builder/A1.Teams-and-Communities/A1.1.Meaning/1.1.4. User-Research/Bank person-skeptikov/personas.md`) is **an input parameter for this Method**, not part of the state of `ECO.SYS.001-lead`. The profiles form a taxonomy of inputs, not the Ontology of the Lead System.

**Permanent location of the bank** — `DS-ecosystem-development/.../1.1.4. User-Research/Bank person-skeptikov/` (move date: 2026-07-11; see the adjacent README.md for usage procedures). The bank contains operational data at the token level, not Pack content. Only this Method belongs in PACK-ecosystem.

## 3. Second Parameter: Communication Type

One Method uses different review Templates for each communication type (post / email / 1:1 message). `ECO.SC.003` specifies this approach: separate Methods by channel are not warranted.

## 4. Usage Mode

`may` means the review is recommended, not required (see `ECO.SC.003` § Communication Quality Check). Skipping the review does not block publication. The findings are recommendations for the author, not contractual obligations.

## 5. Where the Method Applies in ECO.SYS.001

Communication with the Lead is critical at two transitions: `cold → first contact complete` (state 1→2) and `2 → buyer` (`ECO.M.022`). Apply the Method to the material BEFORE sending it, not to the state transition itself.

## 6. Use Cases

See `ECO.SC.003` § Use Cases. The same cases apply to this Method: Alyona before publication / content authoring agent / Marathon Mentor in a 1:1 exchange.

## 7. Out of Scope

- Populating and updating the Persona Bank itself (see `personas.md` § How to Populate the Bank). This is an operational Practice, not part of this Pack Method.
- Setting rules for where and when a review is mandatory. The pilot sets a separate rule: “Before publishing ANY Promotion Funnel material.” This rule is not part of the Method definition.

## Bias-Annotation (tentative)

_(Optional) Where the Practitioner's attention tends to drift._

Tentative — the card is in draft/forming status and still needs calibration through Practice:

| Bias | Direction of distortion |
|------|--------------------------|
| Review complete vs. findings addressed | In `may` mode (§4), Practitioners tend to focus on whether they ran the text through the Persona Bank, not whether they acted on the recommendations. The Method does not guarantee that authors fix the defects it finds, even when it identifies 40 in one run. |
| Persona bank as data vs. persona bank as System | Practitioners tend to treat Personas as properties or attributes of the Lead, even though §2 explicitly defines the bank as an input to the Method: operational data outside the Pack. |

---

> 2026-07-23 — migration to the expanded card format (Forces + Bias-Annotation). Reference Template: `SPF/pack-template/03-methods/_method-card-template.md`.

