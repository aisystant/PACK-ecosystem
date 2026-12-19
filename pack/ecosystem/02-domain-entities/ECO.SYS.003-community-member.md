---
consumer: Alena (Promotion Lead), Production Funnel (ECO.PIPE.002)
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
summary: An individual member of the Community whose Trajectory progresses from Mentor
  to Master as their popularity and recognition grow. The member is a System with
  an individual lifecycle within ECO.SYS.002.
type: sys
valid_from: 2026-07-10
---

# [ECO.SYS.003] Community Member

> **Status: draft.** This is the fourth of five Systems in Alena's presentation. It describes a Community Member who progresses from Mentor to Master and gains popularity and recognition.

## Owner

Alena Chaykovskaya (`DP.ROLE.082`) owns the Domain content: the criteria for advancing from Mentor to Master and the popularity scale. Only the R5 Architect can make structural Changes.

## Instance level

`instance_level: yes` — each Community Member has a database instance with a member Profile and a membership timeline.

## States

| # | State | Description | Characteristic |
|---|-------|-------------|----------------|
| 1 | **Basic Member** | Has just completed `ECO.M.023-buyer-to-member` and holds passive membership | Popularity/recognition = 0 |
| 2 | **Active Subscriber** | The Community of Engineer-Managers subscription model records an explicit timeline: the join date and the most recent payment date | Popularity grows within the Community |
| 3 | **Mentor** | Guides other members through hot-seat Case Reviews and one-on-one sessions | Popularity is high within the Community |
| 4 | **Master** | Has trained a Mentor of their own or launched a product, such as a mini-Marathon | Recognition extends beyond the Community (see the Distinction below) |

**Distinction: popularity ≠ recognition (Alena):** Popularity is a characteristic within the Community (states 2–3). Recognition is a characteristic outside the Community (state 4, supported by `ECO.PIPE.002`). Both characteristics increase monotonically across the transitions `1→2→3→4`, but they use different scales. The scales are not yet formalized and are candidates for future metrics.

## Boundary

**The System includes:** anyone who completes `ECO.M.023-buyer-to-member`, from a passive member to a Master recognized outside the Community.

**The System does NOT include:**
- A Lead (`ECO.SYS.001`) who has not completed the transition.
- The Community as a collective entity (`ECO.SYS.002`). The Member is an element of the Community, not the other way around.
- A club admission quality gate, such as an introductory costume Case Review that provides an alternative entry route to the Community of Engineer-Managers outside the main funnel. This is a mode of `ECO.PIPE.001`, not a Member state. It is a candidate for inclusion in the funnel.

## Boundary states

No exit state requires a separate System. A Master (state 4) remains a Community Member even after gaining recognition outside the Community. The System defines no exit, unlike the Lead System, where Buyer is an explicit exit state.

## Invariants

1. The `Mentor → Master` transition (3→4) requires a concrete production result: the member trains a Mentor of their own or launches a product. Time alone does not qualify. This follows the gate-driven advancement principle in `ECO.M.021-educational-funnel-by-mastery-stages` §3.
2. Internal popularity cannot decline faster than the recorded drop in activity. This rule has no numerical definition yet and is a candidate for future metrics.
3. The System tracks external recognition only from state 4 onward. Before that, it leaves the attribute unset: it is not applicable, not zero.

## Methods

| Method | Transition | File |
|--------|------------|------|
| `ECO.M.023-buyer-to-member` | Buyer (boundary state of ECO.SYS.001) → 1 (Basic Member) | `03-methods/ECO.M.023-buyer-to-member.md` |

The transitions `1→2→3→4` (Member → Mentor → Master) do not yet have separate `ECO.M.NNN` entries. The only documented evidence comes from level 4, the Community of Engineer-Managers. The Methods are candidates for formalization based on hot-seat Practice in the Community of Engineer-Managers.

## Related systems

- `ECO.SYS.002-community.md` — the Supersystem. The Member is an element of the Aggregate.
- `ECO.SYS.001-lead.md` — the preceding status.
- `ECO.PIPE.002-production-pipeline.md` — orchestrates the transitions `2→3→4`.

## Scenarios

1. **A Personal AI Workshop graduate receives a one- to three-month subscription to the Community of Engineer-Managers.** The automatic transition from Buyer to state 1 (Basic Member) still needs clarification. Buyer and Member are distinct states.
2. **A hot-seat Case Review in the Community of Engineer-Managers helps a member become a Mentor.** The `2→3` transition marks the start of production.
3. **A graduate of the Community of Engineer-Managers creates a mini-Marathon.** The `3→4` transition is an example of an internal secondary funnel and a candidate for a new Method or System.

