---
consumer: Head of promotion (DP.ROLE.082), Talent Development Funnel (ECO.PIPE.002)
id: ECO.SYS.003
layer: L1-Promotion
name: Community Member
related:
  realizes:
  - ECO.SC.003
  see_also:
  - ECO.SYS.002
  - ECO.SYS.001
  - ECO.PIPE.002
  uses: []
s2r_families:
- F1
status: draft
summary: An individual Community member who progresses from Mentor to Master and gains
  popularity and recognition. Each Community Member is a System with its own lifecycle
  within ECO.SYS.002.
type: sys
valid_from: 2026-07-10
---

# [ECO.SYS.003] Community Member

> **Status: draft.**

## Owner

The head of promotion (`DP.ROLE.082`) owns the Domain content, including the criteria for progressing from Mentor to Master and the popularity scale. Only the R5 Architect can change the structure.

## Instance level

`instance_level: yes` — the database stores a separate instance for each Community Member, with a member profile and a membership timeline.

## States

| # | State | Description | Characteristic |
|---|-------|-------------|----------------|
| 1 | **basic member** | Just transitioned through `ECO.M.023-buyer-to-member`; membership is passive | Popularity = 0; recognition is not applicable |
| 2 | **active subscriber** | The IWE Workshop subscription model tracks when the member joined and when they last paid | Popularity grows within the Community |
| 3 | **Mentor** | Guides other participants through hot-seat Case Reviews and one-on-one sessions | Popularity is high within the Community |
| 4 | **Master** | Trains a new Mentor or launches a product of their own, such as a spin-off Marathon | Recognition extends beyond the Community (see the Distinction below) |

**Distinction: popularity ≠ recognition.** Popularity measures standing within the Community (states 2–3). Recognition measures standing outside the Community (state 4, in the Talent Development Funnel, `ECO.PIPE.002`). Neither characteristic decreases as members advance through `1→2→3→4` where the characteristic applies. They use separate scales, which still need formal definitions.

## Boundary

**In scope:** Anyone who completes `ECO.M.023-buyer-to-member`, from a passive member to a Master with recognition outside the Community.

**Out of scope:**
- A Lead (`ECO.SYS.001`) who has not completed the transition.
- The Community as a collective entity (`ECO.SYS.002`). A Community Member is part of the Community, not the other way around.
- Club admission screening. For example, the Introductory Suit Review offers an alternative route into the IWE Workshop outside the main funnel. It is a possible route within the Promotion Funnel (`ECO.PIPE.001`), not a Community Member state.

## Boundary states

No exit state requires a separate System. A Master (state 4) remains a Community Member even after gaining external recognition. The model defines no exit, unlike the Lead model, which has an explicit Buyer exit state.

## Invariants

1. The `Mentor → Master` transition (3→4) requires a concrete result: training a new Mentor or launching a product. Time in the role does not qualify. This is the gate-driven progression principle in `ECO.M.021-educational-funnel-by-mastery-stages` §3.
2. Popularity within the Community cannot decline faster than the recorded drop in activity. The model does not yet define this relationship numerically.
3. The model tracks external recognition only from state 4 onward. Before that, leave the attribute unset: it is not applicable, not zero.

## Methods

| Method | Transition | File |
|--------|------------|------|
| `ECO.M.023-buyer-to-member` | Buyer (boundary state of ECO.SYS.001) → 1 (basic member) | `03-methods/ECO.M.023-buyer-to-member.md` |

The model does not yet define separate `ECO.M.NNN` Methods for the `1→2→3→4` transitions. Evidence is limited to the IWE Workshop model. The IWE Workshop's hot-seat practice can inform these Methods.

## Related systems

- `ECO.SYS.002-community.md` — the Supersystem. A Community Member is an element of the Aggregate.
- `ECO.SYS.001-lead.md` — the preceding status.
- `ECO.PIPE.002-production-pipeline.md` — the Talent Development Funnel coordinates the `2→3→4` transitions.

## Scenarios

1. **A graduate of the Personal AI Practicum receives a one- to three-month IWE Workshop subscription.** The transition from Buyer to state 1 (basic member) is automatic in this scenario. The subscription model still needs to specify how it works.
2. **A hot-seat Case Review in the IWE Workshop helps a participant become a Mentor.** This is the `2→3` transition and the start of work in the Talent Development Funnel.
3. **An IWE Workshop graduate creates a spin-off Marathon.** This is the `3→4` transition and an example of a secondary funnel within the Community. It may warrant a separate Method or System.

