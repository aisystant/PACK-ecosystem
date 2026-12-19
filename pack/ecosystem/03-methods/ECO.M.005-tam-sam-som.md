---
created: 2026-03-24
id: ECO.M.005
last_updated: 2026-07-23
related:
- ECO.M.001
- ECO.M.004
s2r_families:
- F4
status: active
title: 'Market Sizing: TAM / SAM / SOM'
type: method
---

# ECO.M.005: Market Sizing: TAM / SAM / SOM

> **Purpose:** Use this method to estimate market size for a strategy or pitch deck.

---

## 1. Definitions

| Metric | What it measures | Question |
|--------|------------------|----------|
| **TAM** (Total Addressable Market) | The entire market, assuming we capture 100% of it | How big is the opportunity? |
| **SAM** (Serviceable Addressable Market) | The portion of TAM we can serve, given our geography, segment, and language coverage | How big is the market we can realistically serve? |
| **SOM** (Serviceable Obtainable Market) | The portion of SAM we can realistically capture in 3–5 years | What is our realistic target? |

**Distinction:** TAM ≠ revenue forecast. TAM sets the upper limit of the opportunity. A revenue forecast is a bottom-up projection (ECO.M.001 §8).

---

## Forces

_(Optional) The competing pressures this method balances._

| Force | Tension |
|-------|---------|
| Top-down (fast, easy to inflate) ↔ bottom-up (realistic, time-consuming) | §2 compares the two approaches. Top-down is fast but easy to inflate. Bottom-up is preferred but requires data on ICP, ARPU, and penetration rate. |
| An ambitious TAM (to attract investors, $10B+ at Series A and later) ↔ a credible SOM (§4: a green flag is 1–5% of SAM with a rationale) | The pressure to inflate the market and tell a bigger story competes with the need for a plausible, verifiable estimate of the share we can capture. |
| One TAM figure for the pitch ↔ the full TAM → SAM → SOM funnel for internal planning | §3 calls for using both approaches and checking whether the estimates differ by less than 15%. This keeps the simple investor story consistent with the detailed internal model. |

---

## 2. Two Approaches

### Top-Down

```
Global EdTech market ($400B)
  → Segment: adult professional development ($44B)
    → Subsegment: online (60%) = $26B
      → Geography: Russian-speaking + English-speaking markets = TAM
```

**Advantage:** It is fast and uses public data.  
**Disadvantage:** It is easy to inflate the estimate. Investors are skeptical of pitches such as “$100B market × 1%.”

### Bottom-Up — Preferred

```
Number of potential customers (ICP)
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
- Number of potential customers who fit the ICP: use census data, LinkedIn, ZoomInfo, or your own data.
- ARPU: use data from current customers or comparable companies.
- Penetration rate: use benchmarks from similar businesses in adjacent markets.

---

## 4. How Investors Assess TAM/SAM/SOM

| What investors look at | Red flag | Green flag |
|------------------------|----------|------------|
| Method | Top-down only | Bottom-up with a top-down cross-check |
| Sources | “According to our estimates” | Public data and data from your own funnel |
| SOM | >10% of SAM in 3 years | 1–5% of SAM with a rationale |
| TAM | <$1B (too small for VC) | $1–10B (seed), $10B+ (Series A and later) |
| Growth | Static market | CAGR >15% |

---

## 5. Failure Modes

| ID | Mistake | Consequence |
|----|---------|-------------|
| FM.TAM.001 | TAM equals the entire industry ($400B for EdTech) | Investors do not believe the estimate and conclude that the team does not know its market. |
| FM.TAM.002 | No bottom-up estimate | No unit economics to back up the pitch, which makes it weaker. |
| FM.TAM.003 | SOM >10% of SAM | Unrealistic expectations can lead to a down round. |
| FM.TAM.004 | Static TAM | Without a growth story, investors ask why they should invest. |

---

## Bias-Annotation

_(Optional) Where a practitioner's attention tends to drift. “Failure Modes” describes what can go wrong. This section describes what draws attention away from what matters._

| Bias | Direction of distortion |
|------|-------------------------|
| Overestimating TAM and underestimating SOM | The large, compelling TAM figure draws attention away from the smaller SOM figure. Yet SOM answers the question “What is our realistic target?” (§1) |
| Favoring top-down over bottom-up | Public data and a story that comes together quickly make top-down sizing more appealing (§2). Bottom-up sizing requires calculating ICP × ARPU × penetration rate, but investors consider it more reliable (§4). |

---

> Format template: `SPF/pack-template/03-methods/_method-card-template.md`.

