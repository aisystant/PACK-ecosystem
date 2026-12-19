---
consumer: Lead (potential ecosystem participant), Alyona (Head of Promotion)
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
summary: Every Lead who enters the Promotion Funnel either becomes a Buyer or remains
  a Lead with an explicitly recorded reason. The Lead's state is traceable throughout
  the funnel cycle.
type: sc
valid_from: 2026-07-10
---

# [ECO.SC.003] Each Lead reaches a decision about buying or joining, with a traceable state

> **Status: draft.** This document records only the promise. `ECO.SYS.001-lead.md` defines the exact Lead states and transitions, the refusal reason vocabulary, and the conversion metrics.

## Promise

**For whom:** The Lead reaches a clear decision instead of getting lost in the process. Alyona (Head of Promotion) gets a manageable, observable funnel instead of a black box.

**Why:** Alyona's presentation on April 19, 2026 identifies five systems in the Promotion Service. The Pack does not yet formalize them. This prevents the team from automating the funnels, connecting them to Subscription, and transferring domain ownership to Alyona without pushing architectural decisions into day-to-day operations.

**What they get:**
- The Lead enters the Promotion Funnel at a recorded entry point.
- The funnel has two outcomes: the Lead becomes a Buyer OR remains a Lead with an explicit reason why the transition did not complete. The transition method is outside this promise's scope.
- No Lead silently disappears. If a Lead stalls, it is visible. The database bridge provides the mechanism for Observability.

**Invariant:** Every Lead who enters the funnel has a traceable state and receives at least one conversion attempt during the funnel cycle.

**Acceptance criterion (draft):** The funnel tracks Lead-to-Buyer conversion. The share of Leads with no conversion attempt during the funnel cycle is 0%.

## Communication quality checks

Before publishing funnel materials for Leads (posts, emails, and 1:1 messages from Mentors), authors **may** run them through `ECO.M.024-lead-persona-verification`. This adversarial check uses the Lead Skeptic Persona Bank (`DS-ecosystem-development/A.Systems-Builder/A1.Teams-and-Communities/A1.1.Meaning/1.1.4. User-Research/Bank person-skeptikov/personas.md`, its permanent location since 2026-07-11). The check is optional, not a mandatory gate.

The Method is not part of this service promise's invariant or failure mode. If the check fails to run, publication can still proceed. Its findings are recommendations for the author, not a contract. `ECO.SYS.001-lead.md` references the Method as `ECO.M.024-lead-persona-verification`.

The communication type parameter (post / email / 1:1 message) selects a run Template within one Method. Each channel does not need its own Method.

## Use cases

1. **Alyona prepares to publish a funnel post or email.** She reads the promotional material, optionally checks it against the Lead Skeptic Persona Bank (`ECO.M.024-lead-persona-verification`, communication type = post), then publishes it or revises it based on the findings.
2. **A content-writing agent (R4 Author) drafts material from a funnel brief.** Before submitting the Draft to Alyona for acceptance, the agent runs the same Method (communication type = post or email). This reduces the share of edits Alyona needs to make.
3. **A Marathon Mentor prepares a 1:1 message for a specific Lead.** The Mentor uses the same Method with communication type = direct message. Only the run Template changes. A separate Method for this channel is not warranted.

## Out of scope

- Exact Lead states and transitions, including the state classification and refusal reason vocabulary (`ECO.SYS.001-lead.md`).
- The implementation of `ECO.M.024-lead-persona-verification` as a separate Pack Artifact.
- The Neon database bridge that provides Observability in practice (`ECO.MAP.BIND.001`).
- The Production Funnel (participant → recognized member). It is a separate System among the five Alyona identifies.

## Related Artifacts

- ContentPipeline generates funnel materials.
- Marketing brings Leads into the scope of this service promise.
- Subscription implements the Lead → Buyer transition.
- `DP.ROLE.082-promotion-service-head.md` describes Alyona's Role as the domain owner for this service promise.

## Model development (Backlog)

> This Backlog records candidate service metrics and planned Ontology work. It is not part of the service promise. Changes here do not require a Review of the invariant. Recorded on 2026-07-16.

### Target metrics (candidates for the domain owner)

- Lead → Buyer conversion (`ECO.M.022`). The binding map `ECO.MAP.BIND.001` makes it observable through the `CLAIM` and `PAYMENT(succeeded)` events.
- Community growth (`ECO.SYS.002`). The metrics derive from `persona.ACCOUNT`, `subscription.CONTRACT`, and `#10 community`.
- Popularity or name recognition of Community Members (`ECO.SYS.003`, states 3→4). No database representation yet (see item 3 below).

### Links between systems and tools

- Marketing brings in Leads.
- Subscription covers the Lead → Buyer transition.
- ContentPipeline supports the Production Funnel (`ECO.PIPE.002`).
- The payment channel implements the transition from deciding to buy to becoming a Buyer.

### Development Backlog

1. Method for the Mentor → Master transition (`ECO.SYS.003` marks the transitions as not formalized). This needs empirical evidence.
2. Materialized view or operational metric for the Community, for the domain owner (`ECO.MAP.BIND.001`, gap matrix item 2). This is a usability issue, not an Architecture issue.
3. Database representation of Master status or recognition outside the Community (gap matrix item 3). Currently, only indirect evidence is available through `INITIATIVE` and `AMBASSADORSHIP`.
4. Quality gate for the Introductory Outfit Case Review (gap matrix item 4). This is a mode of `ECO.PIPE.001`.
5. Secondary funnels within the Community of Engineer-Managers (sub-marathons and the recognized member → producer transition). Feed findings back into the Ontology. They may warrant a new Method or System.

