---
consumer: Lead (potential ecosystem participant), head of promotion
id: ECO.SC.003
layer: L1-Promotion
name: Each Lead reaches a decision about buying or joining, with a traceable state
related:
  extends: []
  realizes: []
  see_also:
  - ECO.SC.001
  uses: []
s2r_families:
- F1
status: draft
summary: Every Lead that enters the Promotion Funnel either becomes a Buyer or remains
  a Lead with an explicitly recorded reason. The Lead's state is traceable throughout
  the funnel cycle.
type: sc
valid_from: 2026-07-10
---

# [ECO.SC.003] Each Lead reaches a decision about buying or joining, with a traceable state

> **Status: draft.** This document defines only the promise. The Lead model (`ECO.SYS.001-lead.md`) covers the exact states and transitions, the list of reasons for declining, and the conversion metrics.

## Promise

**Who it is for:** The Lead gets to a clear decision instead of getting lost in the process. The head of promotion gets a manageable, observable funnel instead of a black box.

**Why:** The Pack does not yet formalize the five systems of the promotion service. This prevents the team from automating its funnels, connecting them to subscriptions, and giving the head of promotion ownership of the domain without pushing Architecture decisions into day-to-day operations.

**What they get:**
- The funnel records where each Lead enters.
- There are two possible outcomes: the Lead becomes a Buyer, or remains a Lead with an explicit reason why the transition did not happen.
- No Lead disappears without a trace. If a Lead gets stuck, it is visible.

**Invariant:** Every Lead that enters the funnel has a traceable state and receives at least one conversion attempt during the funnel cycle.

**Acceptance criterion (draft):** The funnel tracks Lead → Buyer conversion. The share of Leads with no conversion attempt during the funnel cycle is 0%.

## Communication quality control

Before publishing materials for Leads (posts, emails, and one-to-one messages from Mentors), authors **may** run them through `ECO.M.024-lead-persona-verification`. This optional check uses a bank of skeptical Lead Personas to challenge the material (`DS-ecosystem-development/A.Systems-Builder/A1.Teams-and-Communities/A1.1.Meaning/1.1.4. User-Research/Bank person-skeptikov/personas.md`).

The Method is not part of this service promise's invariant or failure mode. If the check fails, publication can still proceed. The findings are recommendations for the author, not a contract. The Lead model (`ECO.SYS.001-lead.md`) links to the Method.

The "communication type" parameter (post / email / one-to-one message) selects a Template. All three channels use the same Method.

## Use cases

1. **The head of promotion is about to publish a funnel post or email.** They review the draft → optionally check it against the bank of skeptical Lead Personas (`ECO.M.024-lead-persona-verification`, with "communication type = post" for a post) → publish it or revise it based on the findings.
2. **A content author agent (R4 Author) drafts material from a funnel brief.** Before submitting the draft to the head of promotion for acceptance, the agent runs the same check with "communication type = post/email." This reduces the number of edits the head of promotion needs to make.
3. **A Marathon Mentor prepares a one-to-one message for a specific Lead.** The Mentor uses the same Method with "communication type = one-to-one message." Only the Template changes; the channel does not need its own Method.

## What this promise does not cover

- The exact Lead states and transitions, including the state types and the list of reasons for declining (`ECO.SYS.001-lead.md`).
- The definition of `ECO.M.024-lead-persona-verification` as a separate Pack Artifact.
- The bridge to the Neon database that makes the funnel observable in practice (`ECO.MAP.BIND.001`).
- The Talent Development Funnel (participant → recognized participant). It is a separate system.

## Related artifacts

- ContentPipeline generates funnel materials.
- Marketing brings Leads into the funnel.
- The subscription system implements the Lead → Buyer transition.
- `DP.ROLE.082-promotion-service-head.md` defines the head of promotion Role, which owns the domain for this service promise.

## Model development (Backlog)

> This Backlog lists proposed metrics for the promotion service and changes to the Ontology. It is not part of the service promise. Changes here do not require a review of the invariant.

### Metrics (proposed targets for the domain owner)

- Lead → Buyer conversion (`ECO.M.022`), observable through the `CLAIM` and `PAYMENT(succeeded)` events mapped in `ECO.MAP.BIND.001`.
- Community growth (`ECO.SYS.002`), measured with metrics derived from `persona.ACCOUNT`, `subscription.CONTRACT`, and `#10 community`.
- Popularity and recognition of Community Members (`ECO.SYS.003`, transition from state 3 to state 4). No database representation supports this metric yet (see item 3 below).

### System relationships

- Marketing brings in Leads.
- The subscription system implements the Lead → Buyer transition.
- ContentPipeline supports the Talent Development Funnel (`ECO.PIPE.002`).
- The payment channel implements the transition from a decision to buy to Buyer status.

### Proposed Ontology changes

1. Define a Method for the Mentor → Master transition. The transitions in `ECO.SYS.003` remain informal pending empirical evidence.
2. Provide a materialized view or operational metric for the Community for the domain owner (`ECO.MAP.BIND.001`, gap matrix item 2). This improves usability without changing the Architecture.
3. Represent Master status and recognition outside the Community in the database (gap matrix item 3). Currently, only `INITIATIVE` and `AMBASSADORSHIP` provide indirect evidence.
4. Add a Quality gate for the Entry Costume Review (gap matrix item 4) as a mode of the Promotion Funnel (`ECO.PIPE.001`).
5. Use feedback from the IWE Workshop's internal funnels to refine the Ontology. These include mini-Marathons and the transition from recognized participant to producer. This may call for a new Method or System.

