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

> Anti-Corruption Layer. It links type-level descriptions in `ECO.SYS.*` to token-level tables in Neon (`DP.ARCH.004-neon-data-architecture.md` v2.6). The Pack remains the source of the domain vocabulary. This map provides the mapping without bringing legacy database names into the Pack.

## Distinction (reminder, FPF A.7)

A Pack type (`ECO.SYS.001-lead.md`) is not a database table (`lead.LEAD`), and a database table is not a database row (a specific record with a `lead_id`). Only the explicit mapping below establishes the relationship. Matching names do not.

## Anti-Corruption Layer: Pack types ↔ Neon tables

This section covers **only** the mapping between Pack entities and database objects. The Operations layer section explains how services use these tables.

### ECO.SYS.001 Lead

| Pack state | Neon table(s) | Columns / condition | Notes |
|---|---|---|---|
| 1 Cold lead | `#11 lead.LEAD` | `lead_id`, `email`, `tg_username`, `first_seen_at`, `self_declaration` | The landing page or acquisition funnel creates the row before Ory registration |
| 2 Completed initial contact or assessment | `#11 lead.FUNNEL_RECORD` | `lead_id`, `event_type`, `occurred_at`, `payload` | A funnel record tracks progress without changing the status of `LEAD` |
| 3 Buyer (boundary state) | `#11 lead.CLAIM` + `#3 payment.PAYMENT` | `CLAIM.account_id`, `PAYMENT.status = 'succeeded'` | A composite event, not a separate row with its own lifecycle (see Gap matrix, item 1) |

### ECO.SYS.002 Community

| Pack state | Neon source | Columns / condition | Notes |
|---|---|---|---|
| 1 Passive base | Aggregate of `#1 persona.ACCOUNT` + `#11 lead.CLAIM` | `ACCOUNT.account_id` exists, but there is no active `#4 subscription.CONTRACT` | Derived, not a separate table |
| 2 Active core forming | Share of `ACCOUNT` records with an active `#4 subscription.CONTRACT` | `CONTRACT.status = 'active'` | Derived metric |
| 3 Active core | `ACCOUNT` cohort + participation in `#10 community` | `CONTRACT.status = 'active'` + records in `MENTORSHIP`/`GROUP`/`INITIATIVE` | Derived metric |

Neon has no dedicated Community table. The collective state of ECO.SYS.002 is entirely derived (see Gap matrix, item 2), as the Pack file specifies.

### ECO.SYS.003 Community Member

| Pack state | Neon table(s) | Columns / condition | Notes |
|---|---|---|---|
| 1 Basic member | `#1 persona.ACCOUNT` + `#4 subscription.CONTRACT` | `ACCOUNT` exists (via `CLAIM`), and `CONTRACT` is missing or inactive | No dedicated status field. The absence of an active contract indicates this state |
| 2 Active subscriber | `#4 subscription.CONTRACT` | `status = 'active'` | Exact match |
| 3 Mentor | `#10 community.MENTORSHIP` | `mentor_account_id = account_id`, and a Keto grant confirms the role | Exact match |
| 4 Master | No dedicated table | Closest indirect evidence: authorship in `#10 community.INITIATIVE` or a record in `AMBASSADORSHIP` | Gap (see Gap matrix, item 3) |

## Operations layer: transition algorithms and events

This section describes **how** services implement transitions using the tables in the Anti-Corruption Layer. Service names, event order, and algorithms belong here, not in the mapping section.

### Lead → Buyer transition (ECO.M.022)

1. The landing page creates or updates records in `#11 lead.LEAD` and `#11 lead.FUNNEL_RECORD` (event_type = activation).
2. When the user registers in Ory, the landing page creates records in `#11 lead.CLAIM` (`lead_id → account_id`) and `#1 persona.ACCOUNT` (`ory_id`).
3. The user pays. The billing webhook creates a `#3 payment.PAYMENT` record with status `succeeded`.
4. The subscription service activates `#4 subscription.CONTRACT` (`activating_payment_id` → `PAYMENT`).
5. In the Pack, buyer is the named boundary state between `CLAIM`+`PAYMENT(succeeded)` and `CONTRACT`. The database has no separate flag.

After `CLAIM`, the lead's personally identifiable information (PII) moves to `#1 persona.ACCOUNT`. The remaining records (`UTM_VISIT`, `FUNNEL_RECORD`) stay in `#11` for funnel analytics. This follows the invariant for `#11` (DP.ARCH.004 §3.11).

### Buyer → Community Member transition (ECO.M.023)

1. An active `#4 subscription.CONTRACT` is required for state 2, active subscriber, in `ECO.SYS.003`.
2. An `ACCOUNT` (via `CLAIM`) without an active contract indicates state 1, basic member.
3. There are two entry channels:
   - **Main funnel:** the transition happens automatically after the user buys a level 3 or higher product.
   - **Alternative channel — quality gate (Entry Suit Review):** there is no dedicated table yet. This is likely a special case of `CONTRACT` with a nonstandard `activating_payment_id`.

### Communication Quality Control (ECO.M.024)

1. The method does not change the Lead state or write directly to the database.
2. The Skeptic Agent reads persona profiles from `DS-ecosystem-development/.../Bank person-skeptikov/personas.md` outside Neon and returns a list of findings to the author.
3. When the author publishes funnel content (a post, email, or one-to-one message), `#9 publication` records it in `POST` and `PUBLICATION_EVENT`. The outbox passes it to `#2 journal` as an author event.

## Boundary conditions for the 12 Neon databases

For each entity database, the table shows whether it touches the promotion domain, which boundary condition applies, and whether database architecture decisions risk leaking into the Pack.

| # | Database | Touches promotion? | Boundary condition | Risk of leakage into the Pack |
|---|---|---|---|---|
| 1 | **persona** | Yes (transition target) | The system creates `ACCOUNT` only after `CLAIM`. Until then, `#11` holds the Lead. PII moves rather than being duplicated. | Low: `ACCOUNT` is the transition target, not part of the Lead ontology |
| 2 | **journal** | Indirectly | This database projects funnel (`#11`), publication (`#9`), and payment (`#3`) events into a single feed. The Pack does not depend on `#2`. | Low: `#2` is a derived stream, not the source of truth for states |
| 3 | **payment** | Yes (transition trigger) | `PAYMENT.status='succeeded'` is necessary for the buyer state, but it is not sufficient. The state also requires `CLAIM`. `PAYER.account_id` is nullable because an organization can pay for an employee. | Medium: a payment is not a decision to buy. The Pack tracks only the transition, not billing |
| 4 | **subscription** | Yes (transition outcome) | `CONTRACT.status='active'` indicates state 2 of `ECO.SYS.003`. `activating_payment_id` links to `#3`. | Medium: subscription is not membership. `ECO.M.023` is a separate method. `CONTRACT` alone does not establish membership |
| 5 | **indicators** | Indirectly | Lead-to-buyer conversion can be a derived metric (`MEASUREMENT`/`BASELINE`). It is not the source of truth for states. | Low: calculations produce indicators. The indicators do not define Pack types |
| 6 | **learning** | Indirectly | Enrollment (`ENROLLMENT`) follows purchase but falls outside the promotion service's scope. The boundary with `ECO.PIPE.001` is the handoff to the product. | Low: learning is the next domain. Keep it separate from promotion |
| 7 | **knowledge** | Indirectly | It indexes ECO.* Pack files in the `platform.ecosystem` namespace. The Pack is the source, and `#7` is the projection. | Low: data flows only from the Pack to #7 |
| 8 | **reference** | Yes (reference data) | `TARIFF`, `PROGRAM`, and `GUIDE` determine which products the lead can choose from. The Pack does not duplicate the reference data. | Medium: tariff changes do not change the ontology. The head of promotion does not own `#8` |
| 9 | **publication** | Yes (channel for reaching leads) | `POST`/`PUBLICATION_EVENT` capture funnel content that influences the lead. Reach analytics (`REACH_ANALYTICS`) are derived. | Medium: funnel content is not the funnel itself. The Pack describes the system, not individual posts |
| 10 | **community** | Yes (states 3→4) | `MENTORSHIP` corresponds to state 3, mentor. `INITIATIVE`/`AMBASSADORSHIP` provide indirect evidence for state 4, master. | Medium: the mentor role in `#10` is distinct from the Pack method for reaching that state |
| 11 | **lead** | Yes (domain core) | `LEAD`, `UTM_VISIT`, `FUNNEL_RECORD`, and `CLAIM` cover the Lead lifecycle up to the transition to Persona. `CLAIM` is a one-time event. | High: the main risk is bringing database names into the Pack. This document keeps them separate |
| 12 | **rewards** | No | Points, achievements, and qualifications fall outside the promotion service's scope. Participants can earn rewards for activity, but that belongs to a different domain. | Low: ownership lies with rewards and the Methods Council, not with the head of promotion |

The **4 special-purpose databases** (health, metabase, payment_registry, secrets) fall outside the promotion service's scope. Observability, BI, the PCI vault, and the OAuth vault do not contain domain states for Lead, Community, or Community Member.

**Review conclusion:** none of the 12 databases requires a new Pack type. The only candidate, Buyer, is a boundary state, not a persistent object (see Gap matrix, item 1).

## Gap matrix

| # | Finding | In the Pack | In the database | Decision |
|---|---|---|---|---|
| 1 | Buyer is not a persistent entity | Boundary state of `ECO.SYS.001` (transition 2→3) | No separate table. The composite event `CLAIM`+`PAYMENT(succeeded)` immediately gives way to `#4 subscription.CONTRACT` | **Do not create `ECO.SYS.004-buyer`.** Every relevant database table maps to an existing type in SYS.001/002/003. The only candidate, Buyer, is a transition event, not a persistent object. |
| 2 | The Community state is derived, not stored | `ECO.SYS.002` describes states 1–3 as attributes of the collective system | No aggregate table. The system derives the state from `ACCOUNT`+`CONTRACT`+`#10 community` | This confirms the Pack model rather than revealing a gap. The Pack file already calls these states aggregate metrics, not an individual lifecycle. Consider a materialized view or metric for the head of promotion to use in daily operations. This is a matter of convenience, not an architecture decision. |
| 3 | Master (state 4, recognition outside the Community) has no direct database equivalent | `ECO.SYS.003 §States`, state 4 | `#10 community.INITIATIVE`/`AMBASSADORSHIP` record activities, not recognition | Leave this gap open. The database does not contain enough evidence to establish recognition. This is a data gap, not an architecture issue. |
| 4 | Entry Suit Review (quality gate) | A mode of `ECO.PIPE.001`, not a state | No separate table in `#3`/`#4`/`#10`. It is likely a special case of `#4 subscription.CONTRACT` with an `activating_payment_id` that does not come through the main funnel | This does not block the mapping. Consider it alongside the methods for the `1→2→3→4` transitions in ECO.SYS.003. |

## Conclusion: Buyer does not need a separate type

The open question in `ECO.SYS.001.md §Boundary states` and `ECO.M.022.md §Open questions` has an answer: **the Pack does not need a new system type**. Every relevant Neon table maps naturally to one of the existing types in `ECO.SYS.001/002/003`. Buyer remains a named boundary state of ECO.SYS.001. The pair of events `CLAIM`+`PAYMENT(succeeded)` from `#11 lead` and `#3 payment` implements it, as `ECO.M.022-lead-to-buyer` already specifies. The database mapping supports the three-system, two-funnel model.

## Links

- `ECO.SYS.001-lead.md`, `ECO.SYS.002-community.md`, `ECO.SYS.003-community-member.md` — mapped Pack types
- `ECO.M.022-lead-to-buyer.md`, `ECO.M.023-buyer-to-member.md` — transition methods implemented by the events in the Operations layer section
- `DP.ARCH.004-neon-data-architecture.md` §3.3 (`#3 payment`), §3.4 (`#4 subscription`), §3.10 (`#10 community`), §3.11 (`#11 lead`) — database schema reference

