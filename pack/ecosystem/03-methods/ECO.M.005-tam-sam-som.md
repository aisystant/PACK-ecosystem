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

# ECO.M.005: Market Sizing — TAM / SAM / SOM

> **Purpose:** Use this method to estimate market size for strategy and pitch decks.

---

## 1. Definitions

| Metric | What it measures | Question |
|--------|------------------|----------|
| **TAM** (Total Addressable Market) | The entire market, assuming we capture 100% | How big is the Opportunity? |
| **SAM** (Serviceable Addressable Market) | The portion of TAM we can serve, given our geography, segment, and language coverage | How big is the market we can realistically serve? |
| **SOM** (Serviceable Obtainable Market) | The portion of SAM we can realistically capture in 3–5 years | What is our realistic target? |

**Distinction:** TAM ≠ revenue forecast. TAM is the upper limit of the Opportunity. A revenue forecast is a bottom-up projection (ECO.M.001 §8).

---

## Forces

_(Optional) The competing pressures this Method balances._

| Force | Tension |
|-------|---------|
| Top-Down (fast, easy to inflate) ↔ Bottom-Up (realistic, labor-intensive) | §2 compares the two approaches. Top-down is fast, but the estimate is easy to inflate. Bottom-up is preferred, but it requires data on ICP, ARPU, and penetration rate. |
| Ambitious TAM (needed to attract investors, $10B+ at Series A and beyond) ↔ credible SOM (§4: 1–5% of SAM with a clear rationale is a green flag) | Pressure to inflate the market to tell a bigger story competes with the need for a credible, verifiable estimate of the share we can capture. |
| A single TAM figure for the pitch ↔ the full TAM→SAM→SOM funnel for internal planning | §3 calls for using both approaches and checking whether the estimates differ by less than 15%. Keep the simple investor narrative consistent with the detailed internal model. |

---

## 2. Two Approaches

### Top-Down

```
Global EdTech market ($400B)
  → Segment: adult professional development ($44B)
    → Subsegment: online (60%) = $26B
      → Geography: Russian-speaking + English-speaking markets = TAM
```

**Advantage:** This approach is fast and uses public data.
**Drawback:** The estimate is easy to inflate. Investors are skeptical of claims like “$100B market × 1%.”

### Bottom-Up — Preferred

```
Number of potential customers who match the ICP
  × Average revenue per user (ARPU)
  × Penetration rate
  = SOM → SAM → TAM
```

**Example for IWE:**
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

**Best practice:** Use both approaches. If the estimates differ by less than 15%, the Assumptions are reliable.

**What to check:**
- Number of potential customers who match the ICP — use census data, LinkedIn, ZoomInfo, or your own data.
- ARPU — use data from current customers or comparable companies.
- Penetration rate — use benchmarks from similar companies in adjacent markets.

---

## 4. How Investors Assess TAM/SAM/SOM

| What investors look at | Red flag | Green flag |
|------------------------|----------|------------|
| Method | Top-down only | Bottom-up with a top-down cross-check |
| Sources | “By our estimates” | Public data and data from our own funnel |
| SOM | >10% of SAM in 3 years | 1–5% of SAM with a clear rationale |
| TAM | <$1B (too small for venture capital) | $1–10B (seed), $10B+ (Series A and beyond) |
| Growth | Static market | CAGR >15% |

---

## 5. Failure modes

| ID | Error | Consequence |
|----|-------|-------------|
| FM.TAM.001 | TAM equals the entire industry ($400B for EdTech) | Investors distrust the estimate and conclude that the team does not know its market. |
| FM.TAM.002 | No bottom-up estimate | The pitch lacks unit economics and is less convincing. |
| FM.TAM.003 | SOM >10% of SAM | Unrealistic expectations can lead to a down round. |
| FM.TAM.004 | Static TAM | Without a growth story, investors see no reason to invest. |

---

## Bias-Annotation

_(Optional) Where the Practitioner's attention tends to drift. “Failure modes” describes what can go wrong. This section describes what tends to draw attention away from what matters._

| Bias | Direction of distortion |
|------|--------------------------|
| Practitioners overestimate TAM and underestimate SOM | Attention gravitates toward TAM because it is a large, inspiring figure. It drifts away from SOM, the smaller figure that actually answers “What is our realistic target?” (§1) |
| Top-Down is more appealing than Bottom-Up | Practitioners gravitate toward Top-Down because public data is readily available and it is quick to build a narrative (§2). Bottom-Up requires calculating ICP × ARPU × penetration rate, but investors consider it more reliable (§4). |

---

> 2026-07-23 — Migration to the expanded card format (Forces + Bias-Annotation). Reference Template: `SPF/pack-template/03-methods/_method-card-template.md`.

