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

This method structures the log of support requests from ecosystem participants by requiring outcome tags. When support closes a request, it assigns at least a basic outcome tag (`success` / `problem`).

## Forces

_(Optional) The competing pressures that the method balances._

| Force | Tension |
|-------|---------|
| Minimal tagging ↔ complete classification | As described in “Levels of detail,” basic tags (`success`/`problem`) are quick to apply across the log. Funnel analysis requires more detail: problem category, funnel stage, and resolution time. Capturing that detail takes more discipline when closing requests. |
| Log structure ↔ tagging effort | As described in “Key Distinction,” tagged records are easy to query by outcome, while free-text records are not. Every extra tag, such as category or stage, takes more time to add and slows down request closure. |
| Value across requests ↔ value for a single request | As described in “What a basic tag enables,” success rates and recurring patterns emerge only after the log has enough records. A tag does not help resolve the individual request. Its value comes from analyzing records together. |

## IPO

- **Input:** A closed request from a participant (a question, blocker, or complaint)
- **Process:** Assign an outcome tag. If the tag is `problem`, optionally add a category.
- **Output:** A structured record ready for aggregation

## Key Distinction

**Without tags:** The log is an archive that you cannot query by outcome.  
**With a basic tag:** The log is an analytical tool.

The same principle applies to structured logging in code: you can query tagged records by outcome, but not free-text records.

## What a basic tag enables

After collecting N records, you can answer these questions:
- What percentage of requests end in success?
- Which patterns recur in requests tagged `problem`?
- Which funnel stage (Onboarding / active participation / exit) has the most problems?

## Levels of detail

| Level | Tags | What it enables |
|-------|------|-----------------|
| Basic | `success` / `problem` | Percentage of successful requests |
| Extended | + problem category | Patterns in the types of blockers |
| Full | + funnel stage, resolution time | Funnel analysis |

## Applies to

- Any log of participant requests (Onboarding, technical support, mentoring)
- Community feedback channels
- Internal helpdesk systems without built-in analytics

## Bias-Annotation

_(Optional) Where practitioners tend to misdirect their attention._

| Bias | Direction of distortion |
|------|--------------------------|
| Tag presence vs. tag accuracy | Support staff focus on checking the box for closure instead of checking whether the tag reflects the actual outcome. They treat a filled field as evidence of accuracy. |
| Basic tagging as a given vs. a choice | Practitioners focus on whether the log has any tags at all (the basic level in “Levels of detail”). They overlook the different questions that extended and full tagging can answer about recurring blockers and funnel performance. The basic level often becomes the limit rather than the starting point. |

## Related

- ECO.M.022 — lead-to-buyer (funnel; outcome tags provide data on where participants drop off)
- ECO.M.023 — buyer-to-member (transition; tags capture blockers at this stage)

---

> On 23 July 2026, this card moved to the expanded format with Forces and Bias-Annotation. Format reference: `SPF/pack-template/03-methods/_method-card-template.md`.

