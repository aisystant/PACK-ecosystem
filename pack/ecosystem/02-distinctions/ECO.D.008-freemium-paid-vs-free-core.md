---
created: 2026-05-22
epistemic_stage: formalized
id: ECO.D.008
name: Freemium with a free core ≠ Freemium with a paid external core
trust: established
type: distinction
---

# ECO.D.008: Freemium with a free core ≠ Freemium with a paid external core

## Distinction

The freemium business model works differently depending on whether the provider pays for the core resource:

| Class | Core resource | Marginal cost per free user | Is free full access viable? |
|-------|---------------|-----------------------------|----------------------------|
| **Classic SaaS** (free plans from Slack, Notion, and Figma) | In-house stack / database calls | Negligible | Yes — a free 15-day trial with full access works |
| **AI wrappers around paid LLMs** (IWE, Claude/GPT wrappers, transcription services, embedding search) | External LLM or API provider that charges for each call | $X per user per month, X > 0 | **No** — the provider loses money unless it covers the cost of goods sold (COGS) |

## Test

“Does a free user cost me $0 per month or $X per month?”

- $0 → A time limit can work (a 15-day trial). The Red Hat model works.
- $X > 0 → Freemium requires a **structural limit**, not just a time limit.

## Viable T1 options for AI wrappers around paid LLMs

- (a) **LLM usage quota** (Discovery tier): Users get N requests per month and pay for additional requests.
- (b) **BYOK** (Bring Your Own Key): Users supply their own API key for the LLM provider. The Platform's COGS is $0.
- (c) **Demo period** with a fixed usage cap. The marketing budget covers the cost.

**BYOK caveat:** BYOK does not solve the retention problem. Users can go directly to the provider. The Platform needs other reasons for users to stay, such as Pack content, rituals, and an Environment for people who create together.

## Contrast with classic SaaS

In classic SaaS products, a free 15-day trial with full access works because database calls and computing resources cost the provider almost nothing. Applying the same model to an AI wrapper without analyzing COGS is a common mistake among early-stage startups.

## Applicability

This Distinction applies to all SaaS products that pay a third-party provider for core calls:
- LLM wrappers (clients for Claude, GPT, or the Anthropic API),
- AI agents that use external models,
- video generation through an API,
- transcription or embedding search.

## Related

- [ECO.SOTA.002](../06-sota/ECO.SOTA.002-freemium-edtech-2025-2026.md) — Freemium Models in EdTech (2025-2026): market data for triangulation.
- [DP.D.086](../../digital-platform/01-domain-contract/01B-distinctions.md#dpd086) — Distribution bundle ≠ coupling (the same Distinction in Architecture).

