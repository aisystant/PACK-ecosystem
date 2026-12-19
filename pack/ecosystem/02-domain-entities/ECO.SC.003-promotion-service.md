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
summary: Each Lead who enters the Promotion Funnel either becomes a Buyer or remains
  a Lead with a documented reason. The Lead's state is traceable throughout the funnel
  cycle.
type: sc
valid_from: 2026-07-10
---

# [ECO.SC.003] Each Lead reaches a decision about buying or joining, with a traceable state

> **Status: draft.** This document states the promise only. It does not define Lead states and transitions, reasons for declining, or conversion metrics. See `ECO.SYS.001-lead.md` for the Lead model.

## Promise

**Who it is for:** The Lead reaches a clear decision instead of getting lost in the process. The head of promotion gets a manageable, observable funnel instead of a black box.

**Why:** On 19 April 2026, the head of promotion outlined five systems for the promotion service. The Pack does not formalize them. This prevents the team from automating the funnels, connecting them to subscriptions, and transferring domain ownership to the head of promotion without pushing architectural decisions into day-to-day operations.

**What they get:**
- The Lead enters the Promotion Funnel with a recorded entry point.
- The Lead either becomes a Buyer OR remains a Lead with a documented reason for not completing the transition.
- No Lead disappears without a trace. The funnel shows when a Lead gets stuck.

**Invariant:** Every Lead who enters the funnel has a traceable state and receives at least one conversion attempt during the funnel cycle.

**Acceptance criterion (draft):** The funnel tracks Lead-to-Buyer conversion. The share of Leads who receive no conversion attempt during the funnel cycle is 0%.

## Communication quality gate

Before publishing funnel materials for Leads (posts, emails, and one-to-one messages from Mentors), authors **may** run them through `ECO.M.024-lead-persona-verification`. This optional adversarial review uses the Skeptical Lead Persona Bank (`DS-ecosystem-development/A.Systems-Builder/A1.Teams-and-Communities/A1.1.Meaning/1.1.4. User-Research/Bank person-skeptikov/personas.md`). The method is linked to `ECO.SYS.001`.

The method is not part of this promise's invariant or failure mode. A failed review does not block publication. The findings are recommendations for the author, not contractual requirements. The method is documented as `ECO.M.024-lead-persona-verification` and linked from `ECO.SYS.001-lead.md`.

The “communication type” parameter (post / email / one-to-one message) selects a review template. All channels use the same method.

## Use cases

1. **The head of promotion prepares to publish a funnel post or email.** They read the promotional material → optionally review it against the Skeptical Lead Persona Bank (`ECO.M.024-lead-persona-verification`, with “communication type = post”) → publish it or revise it based on the findings.
2. **A content authoring agent (R4 Author) drafts material from the funnel brief.** Before submitting the draft to the head of promotion for acceptance, the agent runs the same review with “communication type = post/email.” This reduces the number of edits the head of promotion needs to make.
3. **A Marathon Mentor prepares a one-to-one message for a specific Lead.** The Mentor uses the same method with “communication type = direct message.” Only the review template changes, not the method.

## Out of scope

- Exact Lead states and transitions, including the classification and vocabulary of reasons for declining (`ECO.SYS.001-lead.md`).
- Documenting `ECO.M.024-lead-persona-verification` as a separate Pack Artifact.
- The bridge to the Neon database that provides Observability in practice (`ECO.MAP.BIND.001`).
- The Talent Development Funnel (participant → recognized participant). It is a separate system among the five that the head of promotion outlined.

## Related Artifacts

- ContentPipeline generates funnel materials.
- Marketing brings Leads into the funnel.
- The subscription system implements the Lead → Buyer transition.
- `DP.ROLE.082-promotion-service-head.md` describes the Role of the head of promotion as the domain owner for this promise.

## Model development (Backlog)

> This Backlog lists target metrics for the promotion service and proposed Ontology changes. It is not part of the promise. Changes here do not require a Review of the invariant.

### Metrics (proposed targets for the domain owner)

- Lead → Buyer conversion (`ECO.M.022`; trackable through `CLAIM` + `PAYMENT(succeeded)` events using `ECO.MAP.BIND.001`).
- Community growth (`ECO.SYS.002`; metrics derived from `persona.ACCOUNT` + `subscription.CONTRACT` + `#10 community`).
- Popularity and name recognition of Community Members (`ECO.SYS.003`, states 3→4). The database does not yet represent this directly (see item 3 below).

### Related systems and what they do

- Marketing brings in Leads.
- Subscription implements the Lead → Buyer transition.
- ContentPipeline supports the Talent Development Funnel (`ECO.PIPE.002`).
- The payment channel implements the transition from a decision to buy to Buyer status.

### Development queue (candidates)

1. Define the Mentor → Master transition (`ECO.SYS.003` marks the transitions as not formalized). This requires more empirical evidence.
2. Provide a materialized view or operational Community metric for the domain owner (`ECO.MAP.BIND.001`, gap matrix item 2). This is a usability issue, not an architectural one.
3. Represent Master status and recognition outside the Community in the database (gap matrix item 3). Currently, `INITIATIVE` and `AMBASSADORSHIP` provide only indirect evidence.
4. Define the quality gate for the “Introductory Suit Review” (gap matrix item 4) as a mode of the Promotion Funnel (`ECO.PIPE.001`).
5. Use feedback from the IWE Workshop's internal secondary funnels (mini-marathons and the recognized participant → producer transition) to update the Ontology. This may require a new Method or System.

