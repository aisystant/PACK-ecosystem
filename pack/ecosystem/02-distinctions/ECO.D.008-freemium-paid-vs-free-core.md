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

The freemium business model works differently depending on whether the core resource is free for the provider:

| Class | Core resource | Marginal cost per free user | Is free full access feasible? |
|-------|---------------|-----------------------------|------------------------------|
| **Classic SaaS** (free tiers of Slack, Notion, and Figma) | In-house stack / database calls | Negligible | Yes — a free 15-day trial with full access works |
| **AI wrappers around paid LLMs** (IWE, Claude/GPT wrappers, transcription services, embedding search) | External LLM or API provider charges for each call | $X per user per month, X > 0 | **No** — the provider loses money unless it covers COGS |

## Test

“Does a free user cost me $0 per month or $X per month?”

- $0 → A time-limited free offer (a 15-day trial) is feasible, and the Red Hat model works.
- $X > 0 → Freemium requires a **structural limit**, not just a time limit.

## Viable T1 options for AI wrappers around paid LLMs

- (a) **Limited LLM quota** (Discovery tier): N requests per month, then the user pays.
- (b) **BYOK** (Bring Your Own Key): The user supplies their own API key for the LLM provider, so the platform incurs no LLM costs.
- (c) **Demo period** with a fixed usage cap (the marketing budget covers the costs).

**BYOK caveat:** BYOK does not solve the retention problem. Users can go directly to the provider. The platform needs other reasons for users to stay, such as Pack content, rituals, and an environment for people who work together.

## Contrast with classic SaaS

A free 15-day trial with full access works for classic SaaS products because database calls and compute cost the provider almost nothing. Applying the same model to an AI wrapper without analyzing COGS is a common mistake among early-stage startups.

## Applicability

This distinction applies to all SaaS products that pay a third-party provider for core calls:
- LLM wrappers (Claude, GPT, and Anthropic API clients),
- AI agents that use external models,
- video generation via API,
- transcription and embedding search.

## Related

- [ECO.SOTA.002](../06-sota/ECO.SOTA.002-freemium-edtech-2025-2026.md) — market data on freemium in edtech (for triangulation).
- [DP.D.086](../../digital-platform/01-domain-contract/01B-distinctions.md#dpd086) — Distribution bundle ≠ coupling (the same Distinction in Architecture).

