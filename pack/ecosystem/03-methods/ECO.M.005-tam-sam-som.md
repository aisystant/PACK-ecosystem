---
created: 2026-03-24
id: ECO.M.005
last_updated: 2026-07-23
related:
- ECO.M.001
- ECO.M.004
s2r_families:
- F4
source: Antler, SeedBlink, GoingVC, Qubit Capital, ICanPitch, Salesforce
status: active
title: 'Market Sizing: TAM / SAM / SOM'
type: method
---

# ECO.M.005: Market Sizing: TAM / SAM / SOM

> **Purpose:** Estimate market size for strategy and pitch decks.

---

## 1. Definitions

| Metric | What it measures | Question |
|---------|-------------|--------|
| **TAM** (Total Addressable Market) | The entire market if we capture 100% of it | How big is the opportunity? |
| **SAM** (Serviceable Addressable Market) | The share of TAM we can serve, given our geographic, segment, and language coverage | How big is the market we can realistically serve? |
| **SOM** (Serviceable Obtainable Market) | The share of SAM we can realistically capture in 3–5 years | What is our realistic target? |

**Distinction:** TAM ≠ revenue forecast. TAM is the upper limit of the opportunity. A revenue forecast is a bottom-up projection (ECO.M.001 §8).

---

## Forces

_(Optional) The competing pressures the method balances._

| Force | Tension |
|-------|---------|
| Top-down (fast, easy to inflate) ↔ bottom-up (realistic, time-consuming) | §2 compares the two approaches. Top-down is fast but easy to inflate. Bottom-up is preferred but requires data on the ideal customer profile (ICP), ARPU, and penetration rate. |
| Ambitious TAM (to attract investors, $10B+ at Series A and later) ↔ credible SOM (§4: a green flag is 1–5% of SAM with supporting evidence) | The pressure to inflate the market size for a more compelling pitch conflicts with the need for a credible, verifiable estimate of the share we can capture. |
| A single TAM figure for the pitch ↔ the full TAM→SAM→SOM funnel for internal planning | §3 recommends using both approaches and checking for a gap of less than 15%. This keeps the simple investor narrative consistent with the detailed internal model. |

---

## 2. Two approaches

### Top-down

```
Global EdTech market ($400B)
  → Segment: adult professional development ($44B)
    → Subsegment: online (60%) = $26B
      → Market coverage: Russian- and English-speaking markets = TAM
```

**Advantage:** Fast and uses public data.
**Disadvantage:** Easy to inflate. Investors are skeptical of estimates like “$100B market × 1%.”

### Bottom-up — preferred

```
Number of potential customers who fit the ICP
  × Average revenue per user (ARPU)
  × Penetration rate
  = SOM → SAM → TAM
```

**IWE example:**
```
ICP: practitioners with ≥3 years of experience and an interest in Systems Thinking
Russian-speaking market: ~200K potential customers (~2M IT professionals × 10% fit)
ARPU: $240/year (current)
SOM (3 years): 5K paying customers × $240 = $1.2M ARR
SAM: 200K × $240 = $48M
TAM (including the English-speaking market): 2M × $240 = $480M
```

---

## 3. Validation

**Best practice:** Use both approaches. If the estimates differ by less than 15%, consider the assumptions reliable.

**What to check:**
- Number of customers who fit the ICP — use census data, LinkedIn, ZoomInfo, or your own data
- ARPU — use data from current customers or comparable companies
- Penetration rate — use benchmarks from comparable businesses in adjacent markets

---

## 4. How investors evaluate TAM / SAM / SOM

| What investors look at | Red flag | Green flag |
|-------------|----------|------------|
| Method | Top-down only | Bottom-up with a top-down cross-check |
| Sources | “According to our estimates” | Public data and data from your own funnel |
| SOM | >10% of SAM within 3 years | 1–5% of SAM with supporting evidence |
| TAM | <$1B (too small for VC) | $1–10B (seed), $10B+ (Series A and later) |
| Growth | Static market | CAGR >15% |

---

## 5. Failure modes

| ID | Mistake | Consequence |
|----|--------|-------------|
| FM.TAM.001 | TAM equals the entire industry ($400B for EdTech) | Investors doubt the estimate and conclude that the team does not know its market. |
| FM.TAM.002 | No bottom-up estimate | The pitch lacks unit economics, which weakens it. |
| FM.TAM.003 | SOM >10% of SAM | Unrealistic expectations can lead to a down round. |
| FM.TAM.004 | Static TAM | Without a credible growth story, investors ask why they should invest. |

---

## Bias-Annotation

_(Optional) Where practitioners tend to focus their attention. Failure modes describe what can go wrong. This section describes where attention tends to drift._

| Bias | Direction of distortion |
|------|--------------------------|
| Practitioners overestimate TAM and underestimate SOM | The large, exciting TAM figure draws attention away from the smaller SOM figure, even though SOM answers the question “What is our realistic target?” (§1). |
| Top-down looks more attractive than bottom-up | Practitioners gravitate toward top-down because public data is readily available and it is easy to build a pitch around it (§2). They give less attention to bottom-up because it requires estimating the customer count, ARPU, and penetration rate, even though investors consider it the more reliable approach (§4). |

---

> Format template: `SPF/pack-template/03-methods/_method-card-template.md`.

