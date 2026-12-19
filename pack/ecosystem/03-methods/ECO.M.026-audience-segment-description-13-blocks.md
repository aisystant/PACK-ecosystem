---
created: 2026-07-12
epistemic_stage: forming
id: ECO.M.026
last_updated: 2026-07-23
related:
  see_also:
  - ECO.M.022
  - ECO.M.023
  - ECO.M.024
s2r_families:
- F1
schema_version: 1
status: draft
summary: A structured, 13-block description of a target audience segment, from pain
  points and JTBD to selection criteria and links to other segments
type: method
valid_from: 2026-07-12
---

# Method: Target Audience Segment Description (13 Blocks)

## 1. Definition

This structured template describes one target audience segment for ecosystem products. A common set of blocks makes profiles reproducible and segments comparable.

## Forces

_(Optional) The competing pressures the method balances._

| Force | Tension |
|-------|---------|
| Completeness (13 blocks) ↔ speed of profile creation | The 13 required blocks in §2, from demographics and JTBD to selection criteria and interview examples, make profiles reproducible and segments comparable. Each block adds work when creating a profile. |
| One template for all segments ↔ segment-specific needs | §3 uses the same template for new segments and profile reviews. This makes segments easier to compare, for example by priority tier (block 10), but may require blocks that are not relevant to a particular segment. |
| Measurable criteria (K1–K5) ↔ qualitative blocks | Block 9 in §2 requires measurable criteria for segment membership. Blocks 3, 4, and 7 (pain points, JTBD, and main fear) are qualitative. The method keeps both types of data in one structure. |

## 2. Structure (13 Blocks)

| # | Block | What it describes |
|---|------|--------------|
| 1 | Segment name + main goal | Who belongs to the segment and what they want most, in one phrase |
| 2 | Demographics and situation | Age, status, and life or work context |
| 3 | Pain points | What causes difficulty right now |
| 4 | JTBD (Job-to-Be-Done) | The unmet Need and what people hire the product to do |
| 5 | Barriers to entry | What stops people from getting started or buying |
| 6 | Value proposition | Why our product meets the Need |
| 7 | Main fear | What people fear about the process or the outcome |
| 8 | Link to the state model | Where people are in the Lead journey (ECO.SYS.001) |
| 9 | Selection criteria K1–K5 | Measurable criteria for segment membership |
| 10 | Priority tier assessment | The segment's priority (A/B/C) and the reason for it |
| 11 | Outreach channels | Where and how to reach people |
| 12 | Interview examples | Quotes or facts from actual conversations |
| 13 | Links to other segments | Overlaps, transitions, and competition |

## 3. When to Use

Use this template when adding a segment to the `segment index` or reviewing an existing profile. Use criteria K1–K5 (block 9) to rank and filter segments when planning campaigns.

## 4. Relationship to Related Methods

- Use ECO.M.024 (Persona Verification) **after** writing the description. It checks whether the profile has enough detail for adversarial testing.
- ECO.M.022 (lead→buyer) and ECO.M.023 (buyer→member) use the segment described with this template as an input to the transition.

## 5. Out of Scope

- Creating and populating the skeptic Persona bank (ECO.M.024 §2)
- Deciding the segment's priority (block 10 records the decision but does not explain how to make it)

## Bias-Annotation (tentative)

_(Optional) Where the Practitioner's attention tends to drift._

Tentative — this card is still in draft and has not been calibrated through practice:

| Bias | Direction of distortion |
|------|--------------------------|
| Easy-to-fill blocks vs. blocks that take more work | People filling in the profile focus on blocks for which they already have data, such as demographics and the value proposition. They neglect blocks that take more work: Selection criteria K1–K5 (9) and Interview examples (12). These blocks require actual conversations, not assumptions. |
| Completed template vs. verified profile | People focus on filling in all 13 blocks and overlook the link to ECO.M.024 (§4). Checking the profile against the skeptic Persona bank is a separate step that follows the description and often gets skipped. |

---

> Format template: `SPF/pack-template/03-methods/_method-card-template.md`.

