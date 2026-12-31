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

> Anti-Corruption Layer. It maps type-level descriptions in `ECO.SYS.*` to token-level tables in Neon (`DP.ARCH.004-neon-data-architecture.md` v2.6). The Pack does not adopt legacy database names. It remains the source of the domain vocabulary. This map only defines the correspondence.

## Distinction (reminder, FPF A.7)

Pack type (`ECO.SYS.001-lead.md`) ≠ database table (`lead.LEAD`) ≠ database row (a specific record with a `lead_id`). Only the explicit mapping below establishes the link. Matching names do not.

## Anti-Corruption Layer: Pack types ↔ Neon tables

This section **only** maps Pack entities to database objects. See the Operations layer for how services use these tables.

### ECO.SYS.001 Lead

| Pack state | Neon table(s) | Columns / condition | Notes |
|---|---|---|---|
| 1 provided contact details | `#11 lead.LEAD`, then `#1 persona.ACCOUNT` after registration | `lead_id`, `email`, `tg_username`, `first_seen_at`, `self_declaration` | Requires contact details (`email` or `tg_username`). The database contains a lead row before Ory registration. After registration, the person remains a lead until they pay. |
| 2 tried it | `#11 lead.FUNNEL_RECORD` | `lead_id`, `event_type`, `occurred_at`, `payload` | The database records progress in a separate record rather than changing the `LEAD` status. The map does not yet name the “created a first version” event. |
| 3 buyer (boundary state) | `#11 lead.CLAIM` + `#3 payment.PAYMENT` | `CLAIM.account_id`, `PAYMENT.status = 'succeeded'`, excluding 1-ruble service payments | The map does not yet identify a field that distinguishes a genuine payment from a service payment. This is a composite event, not a separate row with its own lifecycle (see Gap Matrix, item 1). |

### ECO.SYS.002 Community

| Pack state | Neon source | Columns / condition | Notes |
|---|---|---|---|
| 1 passive base | Aggregate of `#1 persona.ACCOUNT` + `#11 lead.CLAIM` | `ACCOUNT.account_id` exists, the person has made a genuine payment, and there is no active `#4 subscription.CONTRACT` | Derived, not a separate table |
| 2 active core forming | Share of `ACCOUNT` records with an active `#4 subscription.CONTRACT` | `CONTRACT.status = 'active'` | Derived metric |
| 3 active core | `ACCOUNT` cohort + participation in `#10 community` | `CONTRACT.status = 'active'` + facts in `MENTORSHIP`/`GROUP`/`INITIATIVE` | Derived metric |

Neon has no dedicated Community table. The collective state of ECO.SYS.002 is entirely derived (see Gap Matrix, item 2), in line with the invariant in the Pack file.

### ECO.SYS.003 Community Member

| Pack state | Neon table(s) | Columns / condition | Notes |
|---|---|---|---|
| 1 basic member | `#1 persona.ACCOUNT` + `#4 subscription.CONTRACT` | `ACCOUNT` exists (via `CLAIM`), the person has made a genuine payment, and `CONTRACT` is missing or inactive | There is no dedicated status field. A prior payment and the absence of an active contract indicate this state. An account with no payment still belongs to a lead. |
| 2 active subscriber | `#4 subscription.CONTRACT` | `status = 'active'` | Exact match |
| 3 mentor | `#10 community.MENTORSHIP` | `mentor_account_id = account_id`, and a Keto grant confirms the role | Exact match |
| 4 master | No dedicated table | Closest indirect evidence: `#10 community.INITIATIVE` (author) / `AMBASSADORSHIP` | Gap (see Gap Matrix, item 3) |

## Operations layer: algorithms and transition events

This section describes **how** services implement transitions using the tables in the Anti-Corruption Layer. Service names, event sequences, and algorithms belong here, not in the mapping section.

### Lead-to-Buyer Transition (ECO.M.022)

1. The landing service writes or updates `#11 lead.LEAD` and `#11 lead.FUNNEL_RECORD` (event_type = activation).
2. When the user registers in Ory, the landing service creates `#11 lead.CLAIM` (`lead_id → account_id`) and `#1 persona.ACCOUNT` (`ory_id`).
3. The user pays. The billing webhook creates `#3 payment.PAYMENT` with status `succeeded`.
4. If the user buys the subscription, the subscription service activates `#4 subscription.CONTRACT` (`activating_payment_id` → `PAYMENT`).
5. In the Pack, “buyer” is a named boundary state after `CLAIM`+`PAYMENT(succeeded)` and, when the user buys the subscription, before `CONTRACT`. The database has no separate flag.

After `CLAIM`, the lead's personally identifiable information (PII) moves to `#1 persona.ACCOUNT`. The remaining data (`UTM_VISIT`, `FUNNEL_RECORD`) stays in `#11` for funnel analytics, in line with the `#11` invariant (DP.ARCH.004 §3.11).

### Buyer-to-Community Member Transition (ECO.M.023)

1. An active `#4 subscription.CONTRACT` is a requirement for state 2, “active subscriber,” in `ECO.SYS.003`.
2. If `ACCOUNT` exists (via `CLAIM`), the person has made a genuine payment, and there is no active contract, the person is in state 1, “basic member.” Without a payment, the person remains a lead.
3. Two entry channels:
   - **Main funnel:** The person transitions automatically after buying a level 3 or higher product.
   - **Alternative channel — quality gate (“Entry Suit Review”):** There is no dedicated table yet. This may be a special case of `CONTRACT` with a nonstandard `activating_payment_id`. It remains a candidate for further review.

### Communication Quality Control (ECO.M.024)

1. The method does not change the lead's state or write directly to the database.
2. The skeptic agent reads profiles from `DS-ecosystem-development/.../Bank person-skeptikov/personas.md` (outside Neon) and returns a list of findings to the author.
3. The service records the publication of funnel material (a post, email, or one-to-one message) in `#9 publication` (`POST`, `PUBLICATION_EVENT`). The outbox passes it to `#2 journal` as an event for the author.

## Boundary conditions across the 12 Neon databases

For each entity database, the table shows (a) whether it touches the promotion domain, (b) which boundary condition applies, and (c) the risk of leaking architecture decisions into the Pack.

| # | Database | Touches promotion? | Boundary condition | Risk of leakage into the Pack |
|---|---|---|---|---|
| 1 | **persona** | Yes (target object) | The service creates `ACCOUNT` only after `CLAIM`. Before then, the lead lives in `#11`. After registration and before the first payment, the lead lives in both `#11` and `#1`. PII moves rather than being duplicated. | Medium: the presence of `ACCOUNT` does not mean the person is no longer a lead. |
| 2 | **journal** | Indirectly | The database collects projections of funnel (`#11`), publication (`#9`), and payment (`#3`) events in a single feed. The Pack does not depend on `#2`. | Low: `#2` is a derived stream, not the source of truth for states. |
| 3 | **payment** | Yes (transition trigger) | `PAYMENT.status='succeeded'` is necessary but not sufficient for the buyer state. The transition also requires `CLAIM`, and a 1-ruble service payment does not count. `PAYER.account_id` is nullable because a legal entity can pay for an employee. | Medium: a payment is not a decision to buy. The Pack captures only the transition, not billing. |
| 4 | **subscription** | Yes (transition result) | `CONTRACT.status='active'` corresponds to state 2 in `ECO.SYS.003`. `activating_payment_id` links to `#3`. | Medium: the subscription is not membership. `ECO.M.023` is a separate method, not something to infer automatically from `CONTRACT`. |
| 5 | **indicators** | Indirectly | Lead-to-buyer conversion can be a derived metric (`MEASUREMENT`/`BASELINE`). It is not the source of truth for states. | Low: indicators are computed and do not define a Pack type. |
| 6 | **learning** | Indirectly | Enrollment (`ENROLLMENT`) follows purchase but falls outside the scope of the promotion service. The boundary with `ECO.PIPE.001` is the handoff to the product. | Low: learning is the next domain. Keep it separate from promotion. |
| 7 | **knowledge** | Indirectly | This database indexes ECO.* Pack files under the `platform.ecosystem` namespace. The Pack is the source, and `#7` is the projection. | Low: the flow goes only from the Pack to #7. |
| 8 | **reference** | Yes (reference data) | `TARIFF`, `PROGRAM`, and `GUIDE` determine which products the promotion service offers to the lead. The Pack does not duplicate the reference data. | Medium: tariff changes do not change the ontology. The head of promotion does not own `#8`. |
| 9 | **publication** | Yes (channel for reaching leads) | `POST`/`PUBLICATION_EVENT` represent funnel materials that influence leads. Reach analytics (`REACH_ANALYTICS`) are derived. | Medium: funnel material is not the funnel itself. The Pack describes the system, not an individual post. |
| 10 | **community** | Yes (states 3→4) | `MENTORSHIP` corresponds to state 3, “mentor.” `INITIATIVE`/`AMBASSADORSHIP` provide indirect evidence for state 4, “master.” | Medium: the mentor role in `#10` is not the Pack method for reaching that state. |
| 11 | **lead** | Yes (domain core) | `LEAD`, `UTM_VISIT`, `FUNNEL_RECORD`, and `CLAIM` cover the lead lifecycle up to registration. From registration until the first payment, `#1 persona.ACCOUNT` also applies. `CLAIM` is a one-time event. | High: the main risk is introducing database names into the Pack. This map keeps them separate. |
| 12 | **rewards** | No | Points, achievements, and qualifications are outside the promotion service. Participants can earn rewards for activity, but that belongs to another domain. | Low: ownership lies with rewards and the Methods Council, not with the head of promotion. |

**Four special-purpose databases** (health, metabase, payment_registry, secrets) fall outside the scope of the promotion service. Observability, BI, the PCI vault, and the OAuth vault do not hold domain states for Lead, Community, or Community Member.

**Review conclusion:** None of the 12 databases requires a new Pack type. The only candidate for a new entity, “buyer,” is a boundary state, not a persistent object (see Gap Matrix, item 1).

## Gap Matrix

| # | Finding | In the Pack | In the database | Decision |
|---|---|---|---|---|
| 1 | “Buyer” is not a persistent entity | Boundary state of `ECO.SYS.001` (transition from state 1 or 2 to state 3) | No separate table. The transition is the composite event `CLAIM`+`PAYMENT(succeeded)`. If the person buys the subscription, `#4 subscription.CONTRACT` follows. | **Do not create `ECO.SYS.004-buyer`.** The database contains no orphaned table without a place in SYS.001/002/003. The only candidate, “buyer,” is a transition event rather than a persistent object. |
| 2 | The collective system “Community” is derived, not stored | `ECO.SYS.002` describes states 1–3 as system attributes. | There is no aggregate table. The state comes from `ACCOUNT`+`CONTRACT`+`#10 community`. | This confirms the Pack description rather than exposing a gap. The Pack file already calls these states an “aggregate metric,” not an individual lifecycle. The mapping makes this explicit. A materialized view or metric may help the head of promotion with day-to-day work. This is a matter of convenience, not an architecture decision. |
| 3 | “Master” (state 4, recognition outside the community) has no direct database equivalent | `ECO.SYS.003 §States`, state 4 | `#10 community.INITIATIVE`/`AMBASSADORSHIP` record facts, not a recognition flag. | Open for further review. The Pack notes that evidence for this state is limited. The bridge does not resolve the gap because the database lacks enough data, not because the architecture needs to change. |
| 4 | “Entry Suit Review” (quality gate) | An operating mode of `ECO.PIPE.001`, not a state | There is no dedicated table in `#3`/`#4`/`#10`. It may be a special case of `#4 subscription.CONTRACT` whose `activating_payment_id` comes from outside the usual funnel. | This does not block the mapping. Review it alongside the transition methods for `1→2→3→4` in ECO.SYS.003. |

## Conclusion on a separate Buyer type

The open question (`ECO.SYS.001.md` §Boundary states, `ECO.M.022.md` §Open questions) has an answer: **the Pack does not need a new system.** The Gap Matrix finds no Neon table that lacks a natural place in the existing `ECO.SYS.001/002/003`. “Buyer” remains a named boundary state of ECO.SYS.001. The event pair `CLAIM`+`PAYMENT(succeeded)` from `#11 lead` and `#3 payment` implements it, as specified by `ECO.M.022-lead-to-buyer`. The mapping confirms the “3 systems + 2 funnels” structure.

## Related references

- `ECO.SYS.001-lead.md`, `ECO.SYS.002-community.md`, `ECO.SYS.003-community-member.md` — Pack types covered by this map
- `ECO.M.022-lead-to-buyer.md`, `ECO.M.023-buyer-to-member.md` — transition methods that use the events in the Operations layer
- `DP.ARCH.004-neon-data-architecture.md` §3.3 (`#3 payment`), §3.4 (`#4 subscription`), §3.10 (`#10 community`), §3.11 (`#11 lead`) — source for the database structure
- HD “Pack type ≠ database table ≠ database row” (`.claude/rules/distinctions.md`)

