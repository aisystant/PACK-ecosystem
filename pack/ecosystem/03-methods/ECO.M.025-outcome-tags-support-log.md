---
created: 2026-07-12
domain: ecosystem / participant-management
epistemic_stage: confirmed
id: ECO.M.025
kind: Method
last_updated: 2026-07-23
name: Outcome Tags for Support Log
pack: PACK-ecosystem
s2r_families:
- F9
schema_version: 1
status: active
tags:
- support
- participant-management
- outcome-tracking
- analytics
- monitoring
trust: observed
type: method
valid_from: 2026-07-07
---

# ECO.M.025 — Outcome Tags for Support Log

## Definition

This method structures the ecosystem's participant support log with required outcome tags. When support staff close a request, they assign it a basic outcome tag (`success` / `problem`).

## Forces

_(Optional) The competing pressures the method balances._

| Force | Tension |
|-------|---------|
| Basic tagging ↔ complete classification | **Levels of detail:** The basic level (`success` / `problem`) lets support staff tag the entire log quickly. Funnel analysis needs more detail, such as the problem category, funnel stage, and time to resolution. Recording those details takes more discipline when closing requests. |
| Queryable records ↔ tagging effort | **Key distinction:** Staff can query tagged records by outcome, but they cannot reliably do this with free text. Each additional tag, such as a category or stage, takes time and slows down request closure. |
| Analytical value at scale ↔ value for a single request | **What the basic tag provides:** Success rates and recurring problem patterns emerge only after the log contains N records. Tagging does not help resolve the individual request. Its value comes from analyzing records together. |

## IPO

- **Input:** A closed participant request (question, blocker, or complaint)
- **Process:** Assign an outcome tag. For `problem`, optionally add a category.
- **Output:** A structured record suitable for aggregation

## Key Distinction

**Without tags:** The log is an archive that staff cannot query by outcome.  
**With a basic tag:** The log becomes an analytical tool.

The same distinction applies to structured logging in code: you can query tagged records by field, but you cannot reliably do this with free text.

## What the Basic Tag Provides

After the log contains N records, you can answer these questions:
- What percentage of requests end in success?
- Which problem patterns recur?
- Which funnel stage (Onboarding / active participation / exit) has the most problems?

## Levels of Detail

| Level | Tags | What it supports |
|-------|------|------------------|
| Basic | `success` / `problem` | Percentage of successful requests |
| Extended | + problem category | Patterns by blocker type |
| Full | + funnel stage, time to resolution | Funnel analysis |

## Applies To

- Any participant support log (Onboarding, technical support, or mentoring)
- Community feedback channels
- Internal help desk systems without built-in analytics

## Bias-Annotation

_(Optional) Where the practitioner's attention tends to drift._

| Bias | Direction of distortion |
|------|--------------------------|
| Tag presence vs. tag accuracy | Support staff focus on checking the box that a tag is present instead of checking whether it reflects the actual outcome. Completeness takes the place of accuracy. |
| Basic level as a default vs. a choice | Staff focus on whether the log has any tags at all (the basic level in the "Levels of Detail" table). They overlook the different questions that extended and full tagging can answer about recurring patterns and funnel performance. The basic level often becomes the limit rather than the starting point. |

## Related

- ECO.M.022 — lead-to-buyer (funnel; outcome tags help identify where leads drop off)
- ECO.M.023 — buyer-to-member (transition; tags record blockers at this stage)

---

> 23 July 2026 — The Method Card moved to the expanded format (Forces + Bias-Annotation). Format reference: `SPF/pack-template/03-methods/_method-card-template.md`.

