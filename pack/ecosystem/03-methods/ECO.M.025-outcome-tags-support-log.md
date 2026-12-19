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

This Method structures the support log for ecosystem participants by requiring outcome tags. When support closes a request, it assigns a basic outcome tag (`success` / `problem`).

## Forces

_(Optional) What competing pressures does the Method balance?_

| Force | Tension |
|-------|---------|
| Basic tagging ↔ classification detail | As shown in “Levels of Detail,” the basic level (`success`/`problem`) makes it easy to tag every request. Funnel analysis needs more detail, such as problem category, funnel stage, and time to resolution. Recording those details takes more discipline when closing a request. |
| Queryable records ↔ tagging effort | As explained in “Key Distinction,” you can query tagged records by outcome, but you cannot do that reliably with free text. Each extra tag, such as category or stage, adds work and slows down request closure. |
| Value across many requests ↔ value for one request | As explained in “What the Basic Tag Provides,” success rates and recurring patterns become visible only after the log contains N records. The tag does not benefit an individual request. Its value comes from aggregating records. |

## IPO

- **Input:** a closed participant request (question, blocker, or complaint)
- **Process:** assign an outcome tag. For `problem`, optionally add a problem category.
- **Output:** a structured record that you can aggregate

## Key Distinction

**Without tags:** the log is an archive that you cannot query by outcome.  
**With a basic tag:** the log is an analytics tool.

The same distinction applies to structured logging in code: you can query tagged records by field, but you cannot do that reliably with free text.

## What the Basic Tag Provides

Once the log contains N records, you can answer the first question. Adding the fields in “Levels of Detail” lets you answer the other two:
- What percentage of requests end successfully?
- What problem patterns recur?
- Which funnel stage (Onboarding / active participation / exit) has the most problems?

## Levels of Detail

| Level | Tags | What it enables |
|---------|------|---------------|
| Basic | `success` / `problem` | Calculate the percentage of successful requests |
| Extended | + problem category | Identify recurring types of blockers |
| Full | + funnel stage, time to resolution | Analyze the funnel |

## Applies To

- Any log of participant requests (Onboarding, technical support, mentoring)
- Community feedback channels
- Internal help desk systems without built-in analytics

## Bias-Annotation

_(Optional) Where does the practitioner's attention tend to drift?_

| Bias | Direction of distortion |
|------|--------------------------|
| Tag presence vs. tag accuracy | Support staff focus on whether the tag is present so they can close the request. They pay less attention to whether it reflects the actual outcome. Completeness takes the place of accuracy. |
| Basic level as a default vs. a choice | Practitioners focus on whether the log uses tags at all (the basic level in “Levels of Detail”). They overlook the different questions that extended and full tagging can answer, from recurring blocker types to funnel analysis. The basic level often becomes the limit rather than the starting point. |

## Related

- ECO.M.022 — lead-to-buyer (funnel; outcome tags provide data on where people drop off)
- ECO.M.023 — buyer-to-member (transition; tags record blockers at this stage)

---

> 2026-07-23 — Migration to the expanded card format (Forces + Bias-Annotation). Reference template: `SPF/pack-template/03-methods/_method-card-template.md`.

