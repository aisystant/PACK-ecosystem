---
consumer: Lead (prospective ecosystem participant), head of promotion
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
  a Lead with a documented reason. The Lead's state is traceable throughout the funnel
  cycle.
type: sc
valid_from: 2026-07-10
---

# [ECO.SC.003] Each Lead reaches a decision about buying or joining, with a traceable state

> **Status: draft.** This document defines the promise only. The Lead model (`ECO.SYS.001-lead.md`) covers the detailed states and transitions, the list of reasons for declining, and the conversion metrics.

## Promise

**Who it serves:** The Lead reaches a clear decision instead of getting lost in the process. The head of promotion gets a funnel they can monitor and manage instead of a black box.

**Why it matters:** The head of promotion identified five systems in the promotion service, but the pack does not yet formalize them. Without those definitions, the team cannot automate the funnels, connect them to subscriptions, or put the head of promotion in charge of the domain without bringing architectural decisions into day-to-day operations.

**What they get:**
- The Lead enters the Promotion Funnel at a recorded entry point.
- The funnel has two possible outcomes: the Lead becomes a buyer, or remains a Lead with a documented reason for not completing the transition.
- No Lead disappears from view without explanation. If a Lead gets stuck, it is visible. The database integration that provides this visibility is outside the scope of the promise.

**Invariant:** Every Lead who enters the funnel has a traceable state and receives at least one attempt to convert them to a buyer during the funnel cycle.

**Draft acceptance criterion:** Track conversion from Lead to buyer. The share of Leads who receive no conversion attempt during the funnel cycle is zero.

## Communication quality checks

Before publishing funnel materials for Leads, such as posts, emails, or one-to-one messages from mentors, authors **may** run them through `ECO.M.024-lead-persona-verification`. This method uses a bank of skeptical Lead personas to challenge the material. The check is not mandatory.

The method does not form part of this service clause's invariant or failure mode. A failed check does not block publication. The findings are recommendations for the author, not contractual requirements. The Lead model (`ECO.SYS.001-lead.md`) links to the method.

The communication type parameter (post / email / one-to-one message) selects a template for the same method. It does not select a separate method for each channel.

## Usage scenarios

1. **The head of promotion is about to publish a funnel post or email.** They review the promotional material, optionally check it against the bank of skeptical Lead personas (`ECO.M.024-lead-persona-verification`, with the communication type set to post), then publish it or revise it based on the findings.
2. **The content-writing agent (R4 Author) drafts material from a funnel brief.** Before submitting the draft to the head of promotion for acceptance, the agent runs the same check with the communication type set to post or email. This reduces the amount of revision the head of promotion needs to request.
3. **A Marathon mentor prepares a one-to-one message for a specific Lead.** The mentor uses the same method with the communication type set to direct message. Only the template changes, not the method.

## Out of scope

- Detailed Lead states and transitions, including the state classification and the list of reasons for declining (`ECO.SYS.001-lead.md`).
- Documenting `ECO.M.024-lead-persona-verification` as a standalone pack artifact.
- The Neon database integration that provides observability in practice (`ECO.MAP.BIND.001`). It depends on other work.
- The Talent Development Funnel, which takes participants from participation to public recognition. It is a separate system among the five identified by the head of promotion.

## Related artifacts

- ContentPipeline generates funnel materials.
- Marketing brings in the Leads covered by this service clause.
- The subscription system implements the transition from Lead to buyer.
- `DP.ROLE.082-promotion-service-head.md` describes the head of promotion role and its ownership of the domain covered by this service clause.

## Model development (backlog)

> The backlog lists target metrics for the promotion service and proposed updates to the ontology. It is not part of the promise. Changes here do not require a review of the invariant.

### Candidate target metrics for the domain owner

- Conversion from Lead to buyer (`ECO.M.022`). Track it using the `CLAIM` and `PAYMENT(succeeded)` events mapped in `ECO.MAP.BIND.001`.
- Community growth (`ECO.SYS.002`). Derive the metrics from `persona.ACCOUNT`, `subscription.CONTRACT`, and `#10 community`.
- Popularity or name recognition of Community Members (`ECO.SYS.003`, states 3→4). No database representation supports this yet. See item 3 below.

### Related work and how it connects

- Marketing brings in Leads.
- Subscriptions implement the transition from Lead to buyer.
- ContentPipeline supports the Talent Development Funnel (`ECO.PIPE.002`).
- The payment channel implements the transition from a decision to buy to buyer status.

### Development backlog candidates

1. A method for the mentor-to-master transition. `ECO.SYS.003` marks the transitions as not yet formalized. The method needs evidence from practice.
2. A materialized view or operational metric for the Community, for use by the domain owner (`ECO.MAP.BIND.001`, gap matrix item 2). This is a matter of convenience, not architecture.
3. A database representation of master status or recognition outside the Community (gap matrix item 3). Currently, only indirect evidence is available through `INITIATIVE` and `AMBASSADORSHIP`.
4. A quality gate for the Introductory Suit Review (gap matrix item 4), as a mode of the Promotion Funnel (`ECO.PIPE.001`).
5. Secondary funnels within the IWE Workshop, including smaller marathons and the transition from recognized participant to producer. Feedback may point to a new method or system in the ontology.

