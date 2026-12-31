---
consumer: Lead (a person who provides contact information and has not yet paid), head
  of promotion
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
summary: Every Lead who enters the Promotion Funnel either becomes a buyer or remains
  a Lead for an explicitly recorded reason. The Lead's state is traceable throughout
  the funnel cycle.
type: sc
valid_from: 2026-07-10
---

# [ECO.SC.003] Each Lead reaches a decision about buying or joining, with a traceable state

> **Status: draft.** This document defines only the promise. The exact Lead states and transitions, the list of reasons for declining, and the conversion metrics belong to the detailed funnel model. See `ECO.SYS.001-lead.md` for the Lead model.

## Promise

**Who it is for:** The Lead gets help reaching a clear decision instead of getting lost in the process. The head of promotion gets a funnel they can manage and monitor instead of a black box.

**Why:** The head of promotion identified five promotion service systems on 19 April 2026. The pack does not yet formalize them. Without those definitions, the team cannot automate the funnels, link them to the subscription, or transfer domain ownership to the head of promotion without carrying architecture decisions into day-to-day operations.

**What they get:**
- Each Lead enters the Promotion Funnel at a recorded entry point.
- At the exit, there are two possible outcomes: the Lead becomes a buyer, or the Lead remains a Lead with an explicit reason why the transition did not happen.
- No Lead drops out unnoticed. The funnel shows where a Lead gets stuck.

**Invariant:** Every Lead who enters the funnel has a traceable state and receives at least one attempt to help them advance during the funnel cycle. An attempt means helping the Lead move to the next state in the Promotion Funnel (`ECO.PIPE.001`). It does not have to be an offer to buy. The Lead model (`ECO.SYS.001`) defines Lead and buyer. The first actual payment makes a Lead a buyer. A decision to buy is not enough.

**Acceptance criterion (draft; detailed targets are outside this promise):** The funnel tracks Lead-to-buyer conversion. The share of Leads who receive no attempt to help them advance during the funnel cycle is zero.

## Communication quality control

Before publication, authors **may** run Lead-facing funnel materials (posts, emails, and 1:1 messages from mentors) through `ECO.M.024-lead-persona-verification`. This is a recommendation, not a mandatory gate. The method challenges the material against a bank of skeptical Lead personas at `DS-ecosystem-development/A.Systems-Builder/A1.Teams-and-Communities/A1.1.Meaning/1.1.4. User-Research/Bank person-skeptikov/personas.md`.

The method is not part of this service clause's invariant or failure mode. A failed run does not block publication. The findings are recommendations for the author, not contractual requirements. The Lead model (`ECO.SYS.001-lead.md`) links to the method.

The “communication type” parameter (post / email / 1:1 message) selects a review template. The same method applies across channels.

## Use cases

1. **The head of promotion prepares to publish a funnel post or email.** They read the draft, optionally check it against the skeptical persona bank with `ECO.M.024-lead-persona-verification` (for a post, set “communication type = post”), then publish it or revise it based on the findings.
2. **A content authoring agent (R4 Author) drafts material from a funnel brief.** Before submitting it to the head of promotion for acceptance, the agent runs the same method with “communication type = post” or “communication type = email”. This reduces how much the head of promotion needs to revise.
3. **A Marathon Mentor drafts a 1:1 message for a specific Lead.** The mentor uses the same method with “communication type = direct message”. Only the review template changes. There is no need for a separate method for each channel.

## Out of scope

- Exact Lead states and transitions, including the classification and list of reasons for declining. See `ECO.SYS.001-lead.md`.
- Documenting `ECO.M.024-lead-persona-verification` as a separate pack artifact.
- The Neon database integration that makes funnel states observable in practice (`ECO.MAP.BIND.001`).
- The Talent Development Funnel, which takes participants from participation to wider recognition. It is a separate system among the five the head of promotion identified.

## Related artifacts

- ContentPipeline generates funnel materials.
- Marketing brings Leads into the funnel.
- The subscription implements the Lead-to-buyer transition.
- `DP.ROLE.082-promotion-service-head.md` describes the head of promotion role and its ownership of this service clause's domain.

## Model development (backlog)

> This backlog lists proposed promotion service metrics and ontology changes. It is not part of the promise. Changes here do not require revisiting the invariant. The backlog was recorded on 16 July 2026.

### Metrics (proposed targets for the domain owner)

- Lead-to-buyer conversion (`ECO.M.022`): use `ECO.MAP.BIND.001` to track `CLAIM` and `PAYMENT(succeeded)` events. Exclude one-ruble operational payments.
- Growth of the Community (`ECO.SYS.002`): derive metrics from `persona.ACCOUNT`, `subscription.CONTRACT`, and `#10 community`.
- Popularity and recognition of Community Members (`ECO.SYS.003`, transition from state 3 to state 4): no direct database representation yet (see item 3 below).

### How the systems connect

- Marketing brings in Leads.
- The subscription implements the Lead-to-buyer transition.
- ContentPipeline supports the Talent Development Funnel (`ECO.PIPE.002`).
- The payment channel implements the transition from a decision to buy to buyer status.

### Development backlog (candidates)

1. Define the method for the mentor-to-master transition. The Community Member model (`ECO.SYS.003`) marks these transitions as not yet formalized. This item needs empirical evidence.
2. Provide the domain owner with a materialized view or operational metric for the Community (`ECO.MAP.BIND.001`, gap matrix item 2). This is a usability question, not an architecture question.
3. Represent master status and recognition outside the Community in the database (gap matrix item 3). The only evidence now comes from indirect signals: `INITIATIVE` and `AMBASSADORSHIP`.
4. Define the quality gate for the “Introductory Suit Review” (gap matrix item 4) as an operating mode of the Promotion Funnel (`ECO.PIPE.001`).
5. Refine the ontology to cover secondary funnels within the IWE Workshop, including smaller marathons and the transition from a recognized participant to a producer. This may require a new method or system.

