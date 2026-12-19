---
created: 2026-07-11
id: ECO.MAP.BIND.001
name: 'Pack↔Database Bridge: Promotion Systems → Neon'
related:
  binds:
  - ECO.SYS.001
  - ECO.SYS.002
  - ECO.SYS.003
  - ECO.PIPE.001
  - ECO.PIPE.002
  db_map: DP.ARCH.004
s2r_families:
- F1
scope: bind
status: draft
valid_from: 2026-07-11
---

# [ECO.MAP.BIND.001] Pack↔Database Bridge: Promotion Systems → Neon

> This Anti-Corruption Layer links type-level descriptions in `ECO.SYS.*` to token-level tables in Neon (`DP.ARCH.004-neon-data-architecture.md` v2.6). Legacy database names stay out of the Pack. The Pack remains the source of the domain vocabulary; this map only defines the mapping.

## Distinction (reminder, FPF A.7)

A Pack type (`ECO.SYS.001-lead.md`) ≠ a database table (`lead.LEAD`) ≠ a database row (a specific record with a `lead_id`). The explicit mapping below defines the relationship. Matching names do not establish it.

## Anti-Corruption Layer: mapping Pack types ↔ Neon tables

This section contains **only** the mapping between Pack entities and database objects. The Operations layer describes how services use these tables.

### ECO.SYS.001 Lead

| Pack state | Neon table(s) | Columns / condition | Notes |
|---|---|---|---|
| 1 Cold lead | `#11 lead.LEAD` | `lead_id`, `email`, `tg_username`, `first_seen_at`, `self_declaration` | The landing/acquisition funnel creates the row before Ory registration. |
| 2 First contact or diagnostic assessment complete | `#11 lead.FUNNEL_RECORD` | `lead_id`, `event_type`, `occurred_at`, `payload` | The funnel records progress as a new record, not as a change to the status of `LEAD`. |
| 3 Buyer (boundary state) | `#11 lead.CLAIM` + `#3 payment.PAYMENT` | `CLAIM.account_id`, `PAYMENT.status = 'succeeded'` | A composite event, not a separate row with its own lifecycle (see Gap matrix, item 1). |

### ECO.SYS.002 Community

| Pack state | Neon source | Columns / condition | Notes |
|---|---|---|---|
| 1 Passive base | Aggregate of `#1 persona.ACCOUNT` + `#11 lead.CLAIM` | `ACCOUNT.account_id` exists; there is no active `#4 subscription.CONTRACT`. | Derived, not a separate table. |
| 2 Active core forming | Share of `ACCOUNT` records with an active `#4 subscription.CONTRACT` | `CONTRACT.status = 'active'` | Derived metric. |
| 3 Active core | `ACCOUNT` cohort + participation in `#10 community` | `CONTRACT.status = 'active'` + records in `MENTORSHIP`/`GROUP`/`INITIATIVE` | Derived metric. |

Neon has no dedicated Community table. The collective state of ECO.SYS.002 is entirely derived (see Gap matrix, item 2), in line with the invariant in the Pack description.

### ECO.SYS.003 Community Member

| Pack state | Neon table(s) | Columns / condition | Notes |
|---|---|---|---|
| 1 Basic member | `#1 persona.ACCOUNT` + `#4 subscription.CONTRACT` | An `ACCOUNT` exists through `CLAIM`; there is no `CONTRACT`, or it is inactive. | There is no dedicated status field. The absence of an active contract indicates this state. |
| 2 Active subscriber | `#4 subscription.CONTRACT` | `status = 'active'` | Exact match. |
| 3 Mentor | `#10 community.MENTORSHIP` | `mentor_account_id = account_id`; a Keto grant confirms the Role. | Exact match. |
| 4 Master | No direct table | Closest indirect evidence: authorship in `#10 community.INITIATIVE` or a record in `AMBASSADORSHIP`. | Gap (see Gap matrix, item 3). |

## Operations layer: transition algorithms and events

This section describes **how** services implement transitions using the tables in the Anti-Corruption Layer. Service names, event order, and algorithms belong here, not in the mapping section.

### Lead → Buyer transition (ECO.M.022)

1. The landing service creates or updates `#11 lead.LEAD` and `#11 lead.FUNNEL_RECORD` (event_type = activation).
2. When the user registers with Ory, the landing service creates `#11 lead.CLAIM` (`lead_id → account_id`) and `#1 persona.ACCOUNT` (`ory_id`).
3. When the user pays, the billing webhook creates `#3 payment.PAYMENT` with status `succeeded`.
4. The subscription service activates `#4 subscription.CONTRACT` (`activating_payment_id` → `PAYMENT`).
5. In the Pack, Buyer is the named boundary state between `CLAIM` + `PAYMENT(succeeded)` and `CONTRACT`. The database has no separate flag.

After `CLAIM`, the Lead's personally identifiable information (PII) moves to `#1 persona.ACCOUNT`. The remaining records (`UTM_VISIT`, `FUNNEL_RECORD`) stay in `#11` for funnel analytics, in line with the `#11` invariant (DP.ARCH.004 §3.11).

### Buyer → Community Member transition (ECO.M.023)

1. An active `#4 subscription.CONTRACT` is a Requirement for state 2, Active subscriber, in `ECO.SYS.003`.
2. If an `ACCOUNT` exists through `CLAIM` but there is no active contract, the Community Member is in state 1, Basic member.
3. There are two entry channels:
   - **Main funnel:** the transition happens automatically after a purchase of a level 3 or higher product.
   - **Alternative channel — quality gate (Introductory Suit Case Review):** this channel has no dedicated table. One candidate is a special case of `CONTRACT` with a nonstandard `activating_payment_id`.

### Communication Quality Review (ECO.M.024)

1. The Method does not change the Lead's state or write directly to the database.
2. The Skeptic Agent reads profiles from `DS-ecosystem-development/.../Skeptic Persona Bank/personas.md` (outside Neon) and returns a list of findings to the author.
3. `#9 publication` records the publication of funnel material (a post, an email, or a one-to-one message) in `POST` and `PUBLICATION_EVENT`. The outbox passes it to `#2 journal` as an event for the author.

## Boundary conditions for the 12 Neon databases

For each entity database, the table shows whether it touches the promotion Domain, which boundary condition applies, and whether Architecture decisions risk leaking into the Pack.

| # | Database | Touches promotion? | Boundary condition | Risk of leakage into the Pack |
|---|---|---|---|---|
| 1 | **persona** | Yes (transition target) | The service creates `ACCOUNT` only after `CLAIM`. Until then, the Lead stays in `#11`. PII moves without duplication. | Low: `ACCOUNT` is the transition target, not part of the Lead Ontology. |
| 2 | **journal** | Indirectly | This database provides a unified feed with projections of funnel events (`#11`), publication events (`#9`), and payment events (`#3`). The Pack does not depend on `#2`. | Low: `#2` is a derived stream, not a source of truth for states. |
| 3 | **payment** | Yes (transition trigger) | `PAYMENT.status='succeeded'` is necessary but not sufficient for the Buyer state. It also requires `CLAIM`. `PAYER.account_id` is nullable because an organization can pay on behalf of an employee. | Medium: do not conflate payment with the decision to buy. The Pack records only the transition, not billing. |
| 4 | **subscription** | Yes (transition result) | `CONTRACT.status='active'` corresponds to state 2 in `ECO.SYS.003`. `activating_payment_id` links to `#3`. | Medium: subscription ≠ membership. `ECO.M.023` is a separate Method, not an automatic inference from `CONTRACT`. |
| 5 | **indicators** | Indirectly | Lead-to-Buyer conversion can be a derived metric (`MEASUREMENT`/`BASELINE`). This database is not a source of truth for states. | Low: the metrics are computed. They do not define the Pack type. |
| 6 | **learning** | Indirectly | Enrollment (`ENROLLMENT`) follows purchase but falls outside the scope of the promotion service. The boundary with `ECO.PIPE.001` is the handoff to the product. | Low: learning is the next Domain. Keep it separate from promotion. |
| 7 | **knowledge** | Indirectly | This database indexes `ECO.*` Pack files in the `platform.ecosystem` namespace. The Pack is the source; `#7` is a Projection. | Low: the direction is Pack → #7 only. |
| 8 | **reference** | Yes (reference data) | `TARIFF`, `PROGRAM`, and `GUIDE` determine which products the service offers the Lead. The Pack does not duplicate the reference data. | Medium: price plan changes do not change the Ontology. The head of promotion does not own `#8`. |
| 9 | **publication** | Yes (channel for reaching Leads) | `POST` and `PUBLICATION_EVENT` represent funnel materials that influence the Lead. Reach analytics (`REACH_ANALYTICS`) are derived. | Medium: funnel material ≠ the funnel itself. The Pack describes the System, not individual posts. |
| 10 | **community** | Yes (states 3→4) | `MENTORSHIP` corresponds to state 3, Mentor. `INITIATIVE` and `AMBASSADORSHIP` provide indirect evidence for state 4, Master. | Medium: the Mentor Role in `#10` is not the Pack Method for the transition. Keep them separate. |
| 11 | **lead** | Yes (core of the Domain) | `LEAD`, `UTM_VISIT`, `FUNNEL_RECORD`, and `CLAIM` cover the Lead's full lifecycle up to the transition to Persona. `CLAIM` is a one-time event. | High: the main risk is bringing database names into the Pack. This map keeps them separate. |
| 12 | **rewards** | No | Points, achievements, and qualifications fall outside the promotion service. Participants can earn rewards for activity, but rewards belong to a different Domain. | Low: ownership lies with rewards and the Method Council, not the head of promotion. |

**4 special-purpose databases** (health, metabase, payment_registry, secrets) fall outside the scope of the promotion service. The Observability and BI databases and the PCI and OAuth vaults do not store Domain states for Lead, Community, or Community Member.

**Review conclusion:** none of the 12 databases requires a new Pack type. The only candidate, Buyer, is a boundary state, not a persistent object (see Gap matrix, item 1).

## Gap matrix

| # | Finding | In the Pack | In the database | Decision |
|---|---|---|---|---|
| 1 | Buyer is not a persistent entity. | A boundary state of `ECO.SYS.001` (transition 2→3). | No separate table. `CLAIM` + `PAYMENT(succeeded)` form a composite event, immediately followed by activation of `#4 subscription.CONTRACT`. | **Do not create `ECO.SYS.004-buyer`.** Every relevant table maps to an existing System in SYS.001/002/003. Buyer, the only candidate, is a transition event, not a persistent object. |
| 2 | Community is a collective System with a derived, not stored, state. | `ECO.SYS.002` describes states 1–3 as attributes of the System. | No aggregate table. The state is computed from `ACCOUNT` + `CONTRACT` + `#10 community`. | No gap. The Pack already defines these states as an Aggregate metric, not an individual lifecycle. The mapping makes that explicit. A materialized view or metric could help the head of promotion with day-to-day work without changing the Architecture. |
| 3 | Master (state 4, recognition beyond the Community) has no direct database equivalent. | State 4 in `ECO.SYS.003 §States`. | `#10 community.INITIATIVE` and `AMBASSADORSHIP` record facts, not a recognition flag. | Leave open. The database does not yet provide enough evidence to map this state. This is a data gap, not an Architecture issue. |
| 4 | Introductory Suit Case Review (quality gate). | A mode of `ECO.PIPE.001` (Promotion Funnel), not a state. | No separate table in `#3`, `#4`, or `#10`. One candidate is a special case of `#4 subscription.CONTRACT` with an `activating_payment_id` that does not follow the standard funnel. | This does not block the mapping. Review it alongside the `1→2→3→4` transition Methods for ECO.SYS.003. |

## Conclusion: no separate Buyer type

**The Pack does not need a new System.** The gap matrix finds no Neon table that lacks a natural place in `ECO.SYS.001/002/003`. Buyer remains a named boundary state of ECO.SYS.001. The pair of events `CLAIM` + `PAYMENT(succeeded)` from `#11 lead` and `#3 payment` implements it, as described in `ECO.M.022-lead-to-buyer`. The database mapping confirms the existing structure of three Systems and two funnels.

## Related documents

- `ECO.SYS.001-lead.md`, `ECO.SYS.002-community.md`, `ECO.SYS.003-community-member.md` — Pack types covered by the mapping
- `ECO.M.022-lead-to-buyer.md`, `ECO.M.023-buyer-to-member.md` — transition Methods implemented by the events in the Operations layer
- `DP.ARCH.004-neon-data-architecture.md` §3.3 (`#3 payment`), §3.4 (`#4 subscription`), §3.10 (`#10 community`), §3.11 (`#11 lead`) — source for the database structure
- HD “Pack type ≠ database table ≠ database row” (`.claude/rules/distinctions.md`)

