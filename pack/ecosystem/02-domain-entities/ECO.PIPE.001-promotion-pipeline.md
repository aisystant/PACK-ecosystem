---
consumer: Head of Promotion, person following the buyer journey
id: ECO.PIPE.001
layer: L1-Promotion
name: Promotion Funnel
related:
  realizes:
  - ECO.SC.003
  see_also:
  - ECO.PIPE.002
  uses:
  - ECO.SYS.001
  - ECO.SYS.002
  - ECO.SYS.003
  - ECO.M.022
  - ECO.M.023
  - ECO.M.024
s2r_families:
- F1
status: draft
summary: Guides a person from everyday life through six states to becoming a buyer,
  with the option of joining the community
type: pipe
valid_from: 2026-07-10
---

# [ECO.PIPE.001] Promotion Funnel

> **Status: draft.** Funnels form the third orchestration layer. Define the systems and methods before creating the funnels.

## Owner

The organizational development manager creates the funnel. The operations manager, acting as head of promotion (`DP.ROLE.082`), then manages it.

## Buyer journey: the person's states

The pack owner decided on 30 December 2026 that the journey starts before the person becomes a lead.

| Code | State | Who they are to us | Their outcome | Method for moving forward | Sign they move forward |
|---|---|---|---|---|---|
| PIPE.001.01 | Goes about life as usual | Does not know us | None | Public education | Restates a new idea in their own words or shares it |
| PIPE.001.02 | Takes an interest | Reader or viewer | Notices a new idea | Public education | Describes their situation |
| PIPE.001.03 | Recognizes the problem as their own | Member of the target audience | Names the problem | Marketing | Shares contact details or connects to the open methods |
| PIPE.001.04 | Explores the options | Lead, or anonymous if they have not shared contact details | Chooses a task to try | Sales | Produces a first version |
| PIPE.001.05 | Tries it out | Lead or anonymous person with hands-on experience | Produces a first version, which someone else then uses | Sales | A first real payment is made on their behalf |
| PIPE.001.06 | Decides to commit | Buyer | Chooses a task to see through | Learning, outside this journey | Works on tasks every week and sees them through |

- This is the usual order, not a requirement. A person can share contact details before state 4. An experienced person can pay for a practicum without a trial. A person can pause at any state and return to it later.
- `ECO.D.038` distinguishes the methods. From the moment a person first signs in with a Community of Engineer-Managers account, the Onboarder (`DP.ROLE.067`) works alongside sales. The Onboarder helps the person sign in and get started. Sales helps them decide.
- The open MCP does not track transition signs for individual anonymous users.
- After state 6, the person continues learning. Community membership is optional.
- This document does not list prices or channels. They change more often than the model.

## What the funnel orchestrates

Sequence of methods applied to systems:

```
Journey states 1–3 (the person is usually not a lead yet)
  → [optional: ECO.M.024 communication quality control]
  → ECO.SYS.001 (Lead, state 1: shares contact details)
  → [optional: ECO.M.024 communication quality control]
  → ECO.SYS.001 (state 2: tries it out)
  → [optional: ECO.M.024]
  → ECO.M.022 (transition to the "buyer" boundary state)
  → [if the person chooses] ECO.M.023 (transition to ECO.SYS.002/003, state 1: basic member)
```

## Boundary

**In scope:** The entire journey from public education to retention. After a person becomes a lead, the funnel maps to levels 0–2 of the first concrete implementation in the Personal Development (LR) Program with Mentors (Navigation Bot + Detector → Systematic Practice Marathon → Composure Practicum).

**Out of scope:**
- Work with the community's active core (progression from mentor to master, and recognition) belongs to `ECO.PIPE.002`.
- Screening for club membership through an alternative channel (the "Introductory Suit Review") falls outside the five original systems. It is not in the current scope, but it could become a method or mode of this funnel.

## Invariants

The funnel inherits the `ECO.SC.003` invariant: every lead who enters the funnel has a traceable state, and there is at least one attempt per funnel cycle to move that lead forward.

## Scenarios

1. **The Systematic Practice Marathon implements `ECO.M.022`.** The marathon is one way to make a first payment. Other options are the subscription and the S1 practicum.
2. **The Composure Practicum creates a small community as a side effect of its group format.** The funnel continues as participants buy the practicum. `ECO.M.023` takes effect, and the community (`ECO.SYS.002`) grows without a separate recruitment step.

