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
|-------|---------------|-----------------------------|-----------------------------|
| **Classic SaaS** (free plans from Slack, Notion, and Figma) | In-house stack / database calls | Negligible | Yes — a free 15-day trial with full access works |
| **AI wrappers built on paid LLMs** (IWE, Claude/GPT wrappers, transcription services, embedding search) | External LLM or API provider that charges for each call | $X per user per month, where X > 0 | **No** — without funding to cover COGS, the provider loses money |

## Test

"Does a free user cost me $0 or $X per month?"

- $0 → A time-limited free offer (a 15-day trial) is viable. The Red Hat model works.
- $X > 0 → Freemium needs a **structural limit**, not just a time limit.

## Viable T1 options for AI wrappers built on paid LLMs

- (a) **Limited LLM quota** (Discovery tier): Users get N requests per month and pay for any additional requests.
- (b) **BYOK** (Bring Your Own Key): Users supply their own API key for the LLM provider. The platform incurs no COGS for those calls.
- (c) **Demo period** with a fixed usage cap: The marketing budget covers the cost.

**BYOK does not solve retention:** Users can switch to the provider directly. The platform needs other reasons for users to stay, such as Pack content, rituals, and an Environment where they can create together.

## Contrast with classic SaaS

A free 15-day trial with full access works for classic SaaS products because database calls and compute cost the provider almost nothing. Applying the same model to an AI wrapper without analyzing COGS is a common early-stage startup mistake.

## Applicability

This Distinction applies to any SaaS product that pays a third-party provider for core calls:
- LLM wrappers (Claude and GPT wrappers, Anthropic API clients),
- AI agents that use external models,
- video generation through an API,
- transcription and embedding search.

## Related entries

- [ECO.SOTA.002](../06-sota/ECO.SOTA.002-freemium-edtech-2025-2026.md) — EdTech freemium market data for cross-checking.
- [DP.D.086](../../digital-platform/01-domain-contract/01B-distinctions.md#dpd086) — Distribution bundle ≠ coupling (the same distinction in Architecture).

