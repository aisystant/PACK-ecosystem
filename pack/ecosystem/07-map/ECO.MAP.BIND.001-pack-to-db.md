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

> Anti-Corruption Layer. It maps type-level descriptions in `ECO.SYS.*` to token-level Neon tables (`DP.ARCH.004-neon-data-architecture.md` v2.6). The Pack remains the source of the domain vocabulary. This map provides correspondences without introducing legacy database names into the Pack.

## Distinction (reminder, FPF A.7)

A Pack type (`ECO.SYS.001-lead.md`) ≠ a database table (`lead.LEAD`) ≠ a database row (a specific record with a `lead_id`). The explicit mapping below establishes the relationship, not matching names.

## Anti-Corruption Layer: Pack types ↔ Neon tables

This section **only** maps Pack entities to database objects. The Operations layer describes how services use these tables.

### ECO.SYS.001 Lead

| Pack state | Neon table(s) | Columns / condition | Notes |
|---|---|---|---|
| 1 Cold lead | `#11 lead.LEAD` | `lead_id`, `email`, `tg_username`, `first_seen_at`, `self_declaration` | The landing page or acquisition funnel creates the row before Ory registration. |
| 2 Completes initial contact or assessment | `#11 lead.FUNNEL_RECORD` | `lead_id`, `event_type`, `occurred_at`, `payload` | The funnel records progress as a new entry, not a change to the `LEAD` status. |
| 3 Buyer (boundary state) | `#11 lead.CLAIM` + `#3 payment.PAYMENT` | `CLAIM.account_id`, `PAYMENT.status = 'succeeded'` | A composite event, not a separate row with its own lifecycle (see Gap matrix, item 1). |

### ECO.SYS.002 Community

| Pack state | Neon source | Columns / condition | Notes |
|---|---|---|---|
| 1 Passive base | Aggregate of `#1 persona.ACCOUNT` + `#11 lead.CLAIM` | `ACCOUNT.account_id` exists; no active `#4 subscription.CONTRACT` | Derived state, not a separate table. |
| 2 Active core forming | Share of `ACCOUNT` records with an active `#4 subscription.CONTRACT` | `CONTRACT.status = 'active'` | Derived metric. |
| 3 Active core | `ACCOUNT` cohort + participation in `#10 community` | `CONTRACT.status = 'active'` + records in `MENTORSHIP`/`GROUP`/`INITIATIVE` | Derived metric. |

Neon has no dedicated Community table. The collective state of ECO.SYS.002 is entirely derived (see Gap matrix, item 2), consistent with the invariant in the Pack file.

### ECO.SYS.003 Community Member

| Pack state | Neon table(s) | Columns / condition | Notes |
|---|---|---|---|
| 1 Basic member | `#1 persona.ACCOUNT` + `#4 subscription.CONTRACT` | `ACCOUNT` exists (via `CLAIM`); `CONTRACT` is absent or inactive | There is no dedicated status field. The absence of an active contract indicates this state. |
| 2 Active subscriber | `#4 subscription.CONTRACT` | `status = 'active'` | Exact match. |
| 3 Mentor | `#10 community.MENTORSHIP` | `mentor_account_id = account_id`; a Keto grant confirms the role | Exact match. |
| 4 Master | No dedicated table | Closest indirect evidence: authorship in `#10 community.INITIATIVE` or a record in `AMBASSADORSHIP` | Gap (see Gap matrix, item 3). |

## Operations layer: transition algorithms and events

This section describes **how** services implement transitions using the tables in the Anti-Corruption Layer. Service names, event order, and algorithms belong here, not in the mapping section.

### Lead → Buyer transition (ECO.M.022)

1. The landing page creates or updates `#11 lead.LEAD` and `#11 lead.FUNNEL_RECORD` (event_type = activation).
2. On Ory registration, the landing page creates `#11 lead.CLAIM` (`lead_id → account_id`) and `#1 persona.ACCOUNT` (`ory_id`).
3. The user pays, and billing-webhook creates `#3 payment.PAYMENT` with status `succeeded`.
4. subscription-service activates `#4 subscription.CONTRACT` (`activating_payment_id` → `PAYMENT`).
5. In the Pack, Buyer names the boundary state between `CLAIM`+`PAYMENT(succeeded)` and `CONTRACT`. The database has no separate flag.

After `CLAIM`, the lead's personally identifiable information moves to `#1 persona.ACCOUNT`. The remaining data (`UTM_VISIT`, `FUNNEL_RECORD`) stays in `#11` for funnel analytics, consistent with the `#11` invariant (DP.ARCH.004 §3.11).

### Buyer → Community Member transition (ECO.M.023)

1. An active `#4 subscription.CONTRACT` is a requirement for state 2, Active subscriber, in `ECO.SYS.003`.
2. An `ACCOUNT` (via `CLAIM`) without an active contract indicates state 1, Basic member.
3. There are two entry channels:
   - **Main funnel:** The transition happens automatically after the user buys a product at level 3 or higher.
   - **Alternative channel — quality gate (Introductory Outfit Review):** This channel has no dedicated table yet. One option to evaluate is a special case of `CONTRACT` with a nonstandard `activating_payment_id`.

### Communication Quality Control (ECO.M.024)

1. The Method does not change the Lead state or write directly to the database.
2. The Skeptic Agent reads profiles from `DS-ecosystem-development/.../Bank person-skeptikov/personas.md` (outside Neon) and returns a list of findings to the author.
3. `#9 publication` (`POST`, `PUBLICATION_EVENT`) records the publication of funnel material (a post, an email, or a one-to-one message). The outbox passes this record to `#2 journal` as an author event.

## Boundary conditions across the 12 Neon databases

For each entity database, this section identifies (a) whether it relates to the promotion Domain, (b) which boundary condition applies, and (c) whether database design decisions risk leaking into the Pack.

| # | Database | Relates to promotion? | Boundary condition | Risk of leakage into the Pack |
|---|---|---|---|---|
| 1 | **persona** | Yes (target entity) | The system creates `ACCOUNT` only after `CLAIM`. Until then, the Lead resides in `#11`. The system moves personally identifiable information without duplicating it. | Low: `ACCOUNT` is the target of the transition, not part of the Lead Ontology. |
| 2 | **journal** | Indirectly | This database projects funnel (`#11`), publication (`#9`), and payment (`#3`) events into a single feed. The Pack does not depend on `#2`. | Low: `#2` is a derived stream, not the source of truth for states. |
| 3 | **payment** | Yes (transition trigger) | `PAYMENT.status='succeeded'` is necessary but not sufficient for the Buyer state. The state also requires `CLAIM`. `PAYER.account_id` is nullable because an organization can pay for an employee. | Medium: A payment is not a decision to buy. The Pack captures only the fact of the transition, not billing. |
| 4 | **subscription** | Yes (transition result) | `CONTRACT.status='active'` corresponds to state 2 of `ECO.SYS.003`. `activating_payment_id` links the contract to `#3`. | Medium: Subscription ≠ membership. `ECO.M.023` defines a separate Method, not an automatic inference from `CONTRACT`. |
| 5 | **indicators** | Indirectly | Lead-to-Buyer conversion can be a derived metric (`MEASUREMENT`/`BASELINE`). This database is not the source of truth for states. | Low: The system calculates indicators. They do not define Pack types. |
| 6 | **learning** | Indirectly | Enrollment (`ENROLLMENT`) follows purchase but falls outside the Promotion Service. The boundary with `ECO.PIPE.001` is the handoff to the product. | Low: Learning is the next Domain, not part of promotion. |
| 7 | **knowledge** | Indirectly | This database indexes ECO.* Pack files under the `platform.ecosystem` namespace. The Pack is the source; `#7` is the Projection. | Low: The direction is only Pack → #7. |
| 8 | **reference** | Yes (reference data) | `TARIFF`, `PROGRAM`, and `GUIDE` determine which products the Lead sees. The Pack does not duplicate this reference data. | Medium: Changes to pricing plans do not change the Ontology. Alyona does not own `#8`. |
| 9 | **publication** | Yes (channel for reaching leads) | `POST`/`PUBLICATION_EVENT` record funnel materials that influence the Lead. The system derives reach analytics (`REACH_ANALYTICS`). | Medium: A piece of funnel material is not the funnel itself. The Pack describes the System, not individual posts. |
| 10 | **community** | Yes (states 3→4) | `MENTORSHIP` corresponds to state 3, Mentor. `INITIATIVE`/`AMBASSADORSHIP` provide indirect evidence for state 4, Master. | Medium: The Mentor Role in `#10` is distinct from the Pack Method for the transition. |
| 11 | **lead** | Yes (core of the Domain) | `LEAD`, `UTM_VISIT`, `FUNNEL_RECORD`, and `CLAIM` cover the Lead lifecycle up to the transition to Persona. `CLAIM` is a one-time event. | High: Database names can leak into the Pack. This document keeps them separate. |
| 12 | **rewards** | No | Points, achievements, and qualifications fall outside the Promotion Service. The platform can reward a participant for activity, but that belongs to a different Domain. | Low: The rewards team and the Methodology Council own this area, not Alyona. |

**4 special-purpose databases** (health, metabase, payment_registry, secrets) fall outside the Promotion Service. Observability, BI, the PCI vault, and the OAuth vault do not contain Domain states for the Lead, Community, or Community Member.

**Review conclusion:** None of the 12 databases requires a new Pack type. The only candidate for a new entity, Buyer, is a boundary state, not a persistent object (see Gap matrix, item 1).

## Gap matrix

| # | Finding | In the Pack | In the database | Decision |
|---|---|---|---|---|
| 1 | Buyer is not a persistent entity | Boundary state of `ECO.SYS.001` (transition 2→3) | No separate table. The composite event `CLAIM`+`PAYMENT(succeeded)` immediately gives way to `#4 subscription.CONTRACT`. | **Do not create `ECO.SYS.004-buyer`.** No table falls outside SYS.001/002/003. The evidence resolves the open question: Buyer is a transition event, not a persistent object. |
| 2 | Community is a collective System whose state the database derives rather than stores | `ECO.SYS.002` describes states 1–3 as System attributes. | No aggregate table. The system calculates the state from `ACCOUNT`+`CONTRACT`+`#10 community`. | This confirms the Pack design rather than identifying a gap. The Pack file describes the states as an aggregate metric, not an individual lifecycle. The mapping makes that explicit. Consider a materialized view or metric for Alyona's operational use. This is a convenience, not an Architecture decision. |
| 3 | Master (state 4, recognition beyond the Community) has no direct database equivalent | `ECO.SYS.003 §States`, state 4 | `#10 community.INITIATIVE`/`AMBASSADORSHIP` record activity, not recognition itself. | Keep this open for follow-up. The bridge does not resolve it because the database lacks sufficient evidence, not because of the Architecture. |
| 4 | Introductory Outfit Review (quality gate) | A mode of `ECO.PIPE.001`, not a state | No dedicated table in `#3`/`#4`/`#10`. This is likely a special case of `#4 subscription.CONTRACT` with an `activating_payment_id` associated with a path outside the main funnel. | This does not block the mapping. Evaluate it alongside the `1→2→3→4` transition Methods for ECO.SYS.003. |

## Conclusion: No separate Buyer type

This resolves the open question in `ECO.SYS.001.md §Boundary states` and `ECO.M.022.md §Open questions`: **the Pack does not need a new System**. The gap matrix finds a natural place for every relevant Neon table in the existing `ECO.SYS.001/002/003` types. Buyer remains a named boundary state of ECO.SYS.001. The event pair `CLAIM`+`PAYMENT(succeeded)` from `#11 lead` and `#3 payment` implements that state exactly as the `ECO.M.022-lead-to-buyer` Method describes it. The database evidence confirms the three-System, two-funnel structure.

## Related references

- `ECO.SYS.001-lead.md`, `ECO.SYS.002-community.md`, `ECO.SYS.003-community-member.md` — Pack types in the mapping
- `ECO.M.022-lead-to-buyer.md`, `ECO.M.023-buyer-to-member.md` — transition Methods that use the events in the Operations layer
- `DP.ARCH.004-neon-data-architecture.md` §3.3 (`#3 payment`), §3.4 (`#4 subscription`), §3.10 (`#10 community`), §3.11 (`#11 lead`) — source for the database structure
- HD “Pack type ≠ database table ≠ database row” (`.claude/rules/distinctions.md`)

