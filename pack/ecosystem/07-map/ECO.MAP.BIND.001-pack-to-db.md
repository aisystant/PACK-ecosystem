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

> Anti-Corruption Layer. It links type-level descriptions in `ECO.SYS.*` to token-level Neon tables (`DP.ARCH.004-neon-data-architecture.md` v2.6). The Pack remains the source of domain terminology. This map provides the mapping without bringing legacy database names into the Pack.

## Distinction (reminder, FPF A.7)

Pack type (`ECO.SYS.001-lead.md`) ≠ database table (`lead.LEAD`) ≠ database row (a specific record with a `lead_id`). The explicit mapping below establishes the link. Matching names do not.

## Anti-Corruption Layer: Pack types ↔ Neon tables

This section **only** maps Pack entities to database objects. The Operations layer describes how Services use these tables.

### ECO.SYS.001 Lead

| Pack state | Neon table(s) | Columns / condition | Notes |
|---|---|---|---|
| 1 Cold Lead | `#11 lead.LEAD` | `lead_id`, `email`, `tg_username`, `first_seen_at`, `self_declaration` | The landing page or acquisition funnel creates the row before Ory registration. |
| 2 Initial contact or diagnosis complete | `#11 lead.FUNNEL_RECORD` | `lead_id`, `event_type`, `occurred_at`, `payload` | A funnel record tracks progress without changing the Lead status. |
| 3 Buyer (boundary state) | `#11 lead.CLAIM` + `#3 payment.PAYMENT` | `CLAIM.account_id`, `PAYMENT.status = 'succeeded'` | A composite event, not a separate row with its own lifecycle (see Gap matrix, item 1). |

### ECO.SYS.002 Community

| Pack state | Neon source | Columns / condition | Notes |
|---|---|---|---|
| 1 Passive base | Aggregate of `#1 persona.ACCOUNT` + `#11 lead.CLAIM` | `ACCOUNT.account_id` exists, but there is no active `#4 subscription.CONTRACT` | Derived state, not a separate table. |
| 2 Active core forming | Share of `ACCOUNT` records with an active `#4 subscription.CONTRACT` | `CONTRACT.status = 'active'` | Derived metric. |
| 3 Active core | `ACCOUNT` cohort + participation in `#10 community` | `CONTRACT.status = 'active'` + records in `MENTORSHIP`/`GROUP`/`INITIATIVE` | Derived metric. |

Neon has no dedicated Community table. The collective state of ECO.SYS.002 is entirely derived (see Gap matrix, item 2), as the Pack file specifies.

### ECO.SYS.003 Community Member

| Pack state | Neon table(s) | Columns / condition | Notes |
|---|---|---|---|
| 1 Basic Member | `#1 persona.ACCOUNT` + `#4 subscription.CONTRACT` | `ACCOUNT` exists (via `CLAIM`), but `CONTRACT` is absent or inactive | There is no dedicated status field. The absence of an active contract identifies this state. |
| 2 Active Subscriber | `#4 subscription.CONTRACT` | `status = 'active'` | Exact match. |
| 3 Mentor | `#10 community.MENTORSHIP` | `mentor_account_id = account_id`, with a Keto grant that confirms the Role | Exact match. |
| 4 Master | No dedicated table | Closest indirect evidence: `#10 community.INITIATIVE` (as author) / `AMBASSADORSHIP` | Gap (see Gap matrix, item 3). |

## Operations layer: transition algorithms and events

This section describes **how** Services implement transitions using the tables in the Anti-Corruption Layer. Service names, event order, and algorithms belong here, not in the mapping section.

### Lead → Buyer transition (ECO.M.022)

1. The landing page creates or updates `#11 lead.LEAD` and `#11 lead.FUNNEL_RECORD` (event_type = activation).
2. When the user registers in Ory, the landing page creates `#11 lead.CLAIM` (`lead_id → account_id`) and `#1 persona.ACCOUNT` (`ory_id`).
3. When the user pays, the billing webhook creates `#3 payment.PAYMENT` with status `succeeded`.
4. The subscription Service activates `#4 subscription.CONTRACT` (`activating_payment_id` → `PAYMENT`).
5. In the Pack, Buyer is the named boundary state between `CLAIM`+`PAYMENT(succeeded)` and `CONTRACT`. The database has no separate flag for it.

After `CLAIM`, the Lead's personally identifiable information (PII) moves to `#1 persona.ACCOUNT`. The remaining records (`UTM_VISIT`, `FUNNEL_RECORD`) stay in `#11` for funnel analytics, in line with the `#11` invariant (DP.ARCH.004 §3.11).

### Buyer → Community Member transition (ECO.M.023)

1. An active `#4 subscription.CONTRACT` is required for state 2, Active Subscriber, in `ECO.SYS.003`.
2. If `ACCOUNT` exists (via `CLAIM`) but no active contract exists, the Community Member is in state 1, Basic Member.
3. Two entry channels:
   - **Main funnel:** The transition happens automatically after the purchase of a level 3 or higher product.
   - **Alternative channel — quality gate (Entry Suit Review):** This channel has no dedicated table. It may be a special case of `CONTRACT` with a nonstandard `activating_payment_id`.

### Communication Quality Control (ECO.M.024)

1. The Method does not change the Lead's state or write directly to the database.
2. The Skeptic Agent reads persona profiles from `DS-ecosystem-development/.../Bank person-skeptikov/personas.md` outside Neon and returns its findings to the author.
3. The publication Service records the publication of funnel material (a post, email, or one-to-one message) in `#9 publication` (`POST`, `PUBLICATION_EVENT`). The outbox then passes it to `#2 journal` as an event attributed to the author.

## Boundary conditions across the 12 Neon databases

For each entity database, this section notes (a) whether it concerns the promotion domain, (b) which boundary condition applies, and (c) the risk that database Architecture details enter the Pack.

| # | Database | Concerns promotion? | Boundary condition | Risk of leaking database details into the Pack |
|---|---|---|---|---|
| 1 | **persona** | Yes (transition target) | `ACCOUNT` creation requires `CLAIM`. Until then, the Lead remains in `#11`. PII moves to the account without duplication. | Low: `ACCOUNT` is the transition target, not part of the Lead Ontology. |
| 2 | **journal** | Indirectly | The journal combines projected funnel (`#11`), publication (`#9`), and payment (`#3`) events into one feed. The Pack does not depend on `#2`. | Low: `#2` is a derived stream, not the source of truth for states. |
| 3 | **payment** | Yes (transition trigger) | `PAYMENT.status='succeeded'` is necessary for the Buyer state, but it is not sufficient: `CLAIM` is also required. `PAYER.account_id` allows null values because a legal entity can pay for an employee. | Medium: A payment is not a decision to buy. The Pack records the transition, not billing. |
| 4 | **subscription** | Yes (transition result) | `CONTRACT.status='active'` corresponds to state 2 of `ECO.SYS.003`. `activating_payment_id` links to `#3`. | Medium: Subscription ≠ membership. `ECO.M.023` defines a separate Method. Do not infer the transition from `CONTRACT` alone. |
| 5 | **indicators** | Indirectly | Lead-to-Buyer conversion can be a derived metric (`MEASUREMENT`/`BASELINE`). The indicators database is not the source of truth for states. | Low: Indicators are calculated values. They do not define Pack types. |
| 6 | **learning** | Indirectly | Enrollment (`ENROLLMENT`) follows purchase but falls outside the scope of the promotion function. `ECO.PIPE.001` ends at handoff to the product. | Low: Learning is the next Domain. Keep it separate from promotion. |
| 7 | **knowledge** | Indirectly | This database indexes ECO.* Pack files in the `platform.ecosystem` namespace. The Pack is the source, and `#7` is the Projection. | Low: The flow runs only from the Pack to #7. |
| 8 | **reference** | Yes (reference data) | `TARIFF`, `PROGRAM`, and `GUIDE` determine which products a Lead can choose. The Pack does not duplicate the reference data. | Medium: Pricing changes do not change the Ontology. The head of promotion does not own `#8`. |
| 9 | **publication** | Yes (channel for reaching Leads) | `POST`/`PUBLICATION_EVENT` represent funnel materials that influence the Lead. Reach analytics (`REACH_ANALYTICS`) are derived. | Medium: Funnel material is not the funnel itself. The Pack describes the System, not individual posts. |
| 10 | **community** | Yes (states 3→4) | `MENTORSHIP` corresponds to state 3, Mentor. `INITIATIVE`/`AMBASSADORSHIP` provide indirect evidence for state 4, Master. | Medium: The Mentor Role in `#10` is not the Pack Method for transitioning to that state. |
| 11 | **lead** | Yes (domain core) | `LEAD`, `UTM_VISIT`, `FUNNEL_RECORD`, and `CLAIM` cover the Lead's entire lifecycle before the transition to a Persona. `CLAIM` occurs once. | High: The main risk is importing database names into the Pack. This map keeps them separate. |
| 12 | **rewards** | No | Points, achievements, and qualifications are outside the promotion function. Participants can earn rewards for activity, but rewards belong to a different Domain. | Low: The rewards function and the Method Council own this Domain, not the head of promotion. |

**Four special-purpose databases** (health, metabase, payment_registry, secrets) fall outside the scope of the promotion function. The Observability, BI, PCI vault, and OAuth vault databases contain no Domain states for the Lead, Community, or Community Member.

**Review conclusion:** None of the 12 databases requires a new Pack type. Buyer is the only candidate for a new entity, and the mapping confirms that it is a boundary state, not a persistent object (see Gap matrix, item 1).

## Gap matrix

| # | Finding | In the Pack | In the database | Decision |
|---|---|---|---|---|
| 1 | Buyer is not a persistent entity. | Boundary state in `ECO.SYS.001` (transition 2→3). | No separate table. The composite event `CLAIM`+`PAYMENT(succeeded)` leads directly to `#4 subscription.CONTRACT`. | **Do not create `ECO.SYS.004-buyer`.** The database has no orphaned table that falls outside SYS.001/002/003. Buyer is a transition event, not a persistent object. |
| 2 | The Community, as a collective System, has a derived state rather than a stored one. | `ECO.SYS.002` describes states 1–3 as System attributes. | No aggregate table. The state derives from `ACCOUNT`+`CONTRACT`+`#10 community`. | This confirms the existing model rather than exposing a gap. The Pack file calls these states an aggregate metric, not an individual lifecycle. A materialized view or metric could help the head of promotion in day-to-day work. This is a convenience, not an Architecture decision. |
| 3 | Master (state 4, recognition beyond the Community) has no direct database equivalent. | State 4 in the States section of `ECO.SYS.003`. | `#10 community.INITIATIVE`/`AMBASSADORSHIP` record activity, not recognition. | Leave the mapping open. The database lacks enough evidence. This is a data gap, not an Architecture issue. |
| 4 | Entry Suit Review is a quality gate. | An entry mode for `ECO.PIPE.001`, not a state. | No separate table in `#3`/`#4`/`#10`. It may be a special case of `#4 subscription.CONTRACT` with an `activating_payment_id` outside the usual funnel. | This does not block the mapping. Revisit it alongside the `1→2→3→4` transition Methods for ECO.SYS.003. |

## Conclusion: Does Buyer need a separate type?

**The Pack does not need a new System.** The Gap matrix finds no Neon table that does not fit naturally under `ECO.SYS.001/002/003`. Buyer remains a named boundary state of ECO.SYS.001. The pair of events `CLAIM`+`PAYMENT(succeeded)` from `#11 lead` and `#3 payment` implements the state as specified in `ECO.M.022-lead-to-buyer`. The mapping confirms the structure of three Systems and two funnels.

## Links

- `ECO.SYS.001-lead.md`, `ECO.SYS.002-community.md`, `ECO.SYS.003-community-member.md` — Pack types covered by the mapping
- `ECO.M.022-lead-to-buyer.md`, `ECO.M.023-buyer-to-member.md` — transition Methods implemented by the events in the Operations layer
- `DP.ARCH.004-neon-data-architecture.md` §3.3 (`#3 payment`), §3.4 (`#4 subscription`), §3.10 (`#10 community`), §3.11 (`#11 lead`) — source for the database structure

