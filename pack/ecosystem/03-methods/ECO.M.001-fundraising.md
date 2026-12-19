---
created: 2026-03-21
id: ECO.M.001
related:
- DS-ecosystem-development/A3.1.Meaning/3.1.1. Investment-Attraction/
- ECO.D.001
- ECO.SOTA.001
s2r_families:
- F7
sota_status: enriched
status: active
title: Fundraising
type: method
updated: 2026-07-22
---

# ECO.M.001: Fundraising

> **Purpose:** This card is the source of truth for knowledge about fundraising for the ecosystem.
> **Status:** Initial — this card collects the first set of findings and expands with each iteration.

---

## 1. Definition

Fundraising is a Method for raising external capital to scale the ecosystem. It includes preparing pitch materials, valuing the company, negotiating with investors, and structuring the deal.

**Distinction:** Fundraising ≠ Sales. In fundraising, you sell a stake in the company’s future. In sales, you sell a product today.

---

## Forces

_Optional: What competing pressures does this Method balance?_

| Force | Tension |
|-------|---------|
| Clarity ↔ Accuracy | “Clarity 100% > Accuracy 100%” (§7). A pitch that investors can understand in 60 seconds inevitably leaves out details that matter later in due diligence. |
| Fundraising speed ↔ Deal terms (dilution) | Closing a round quickly (in weeks with a SAFE) reduces transaction costs but usually yields less favorable terms than a slower priced round with full due diligence. |
| Optimistic narrative ↔ Forecast credibility | Investors respond to a confident traction narrative (§9), but a bottom-up model (§8) requires you to acknowledge risks and test sensitivity. Overconfidence leads to FM.FR.011 (no sensitivity analysis). |

## 2. Key Terms (Ubiquitous Language)

| Term | Definition |
|------|------------|
| **Pitch deck** | An 8–12-slide presentation for investors |
| **Elevator pitch** | A spoken description that takes 30 seconds or less |
| **One-pager** | A one-page summary that helps investors decide whether to learn more |
| **Pre-money valuation** | The company’s valuation BEFORE the investment |
| **Post-money valuation** | The pre-money valuation plus the investment amount |
| **Dilution** | A reduction in the founders’ ownership percentage when the company raises capital |
| **Term sheet** | A document that outlines the deal terms before the parties finalize the legal agreements |
| **SAFE** | Simple Agreement for Future Equity, a simplified financing instrument from YC |
| **Convertible note** | A loan that converts into equity |
| **Cap table** | A table that shows who owns what share of the company |
| **Runway** | How many months the company can operate before it runs out of cash |
| **Burn rate** | Monthly spending |
| **ARR** | Annual Recurring Revenue |
| **MRR** | Monthly Recurring Revenue |
| **LTV** | Lifetime Value: total revenue from one customer over the customer relationship |
| **CAC** | Customer Acquisition Cost: the cost of acquiring a customer |
| **Traction** | Evidence of demand, such as revenue, users, and growth |
| **PMF** | Product-Market Fit: evidence that the product meets market demand |
| **Series A/B/C** | Funding rounds as the company grows |

---

## 3. Rounds and Stages

| Stage | Typical Amount | Typical Valuation | What It Demonstrates |
|-------|----------------|-------------------|----------------------|
| **Pre-seed** | $100K–$1M | $2–10M | Idea + team + MVP |
| **Seed** | $1M–$10M | $5–50M | Traction + PMF signals |
| **Series A** | $10M–$30M | $30–100M | Proven PMF + repeatable growth |
| **Series B** | $30M–$100M | $100M+ | Scale + unit economics |

---

## 4. Pitch Deck Structure (SOTA)

**Sequoia framework (classic):**
1. Problem
2. Solution
3. Market (TAM/SAM/SOM)
4. Product
5. Traction
6. Team
7. Business model
8. Competition
9. Financials
10. Ask

**YC framework (minimalist):**
1. What do you do? (1 sentence)
2. How big is the market?
3. What progress have you made?
4. What makes your approach unique?

---

## 5. Fundraising Distinctions

> Sections 5.1–5.4 are part of this Method, not separate Pack entities. They do not have their own codes (SPF.SPEC.001).

### 5.1 Traction ≠ Vanity Metrics
- **Traction:** Revenue, retention, NPS, paying customers, B2B contracts
- **Vanity metrics:** Downloads, registrations, page views, social media followers

### 5.2 Valuation ≠ Revenue Multiple
- At seed, valuation reflects potential × team × competitive advantage, not just N × ARR.
- Frameworks: Berkus, Scorecard, Risk Factor Summation

### 5.3 Dilution Is an Exchange, Not a Loss
- If investors receive 20% for $10M at a $50M post-money valuation, the founders own 80% of a company valued at $50M.
- Rule of thumb: 15–25% dilution per round is normal. More than 30% is a red flag.

### 5.4 PMF Signals (Seed Stage)
- Retention above 40% after 6 months
- Organic growth through word of mouth
- Customers who pay without discounts
- B2B customers who make repeat purchases
- NPS above 50

---

## Bias-Annotation

_Optional: Where does the Practitioner’s attention tend to drift?_

| Bias | Direction of Distortion |
|------|-------------------------|
| Vanity metrics instead of traction | Practitioners gravitate toward numbers that are easy to show, such as downloads and registrations, instead of more meaningful numbers that are harder to obtain, such as revenue and retention. See §5.1. |
| Optimism through top-down projections | “$100B TAM × 1%” feels convincing to founders because it lets them ignore funnel bottlenecks. A bottom-up model (cohort × conversion × ARPU) exposes the weaknesses that a top-down model hides. |

## 6. Failure Modes

| Mistake | Consequence | How to Avoid It |
|---------|-------------|-----------------|
| Inflated pre-money valuation | A later down round undermines trust. | Use benchmarks for the stage and industry. |
| No clear ask (how much and for what) | Investors do not understand what they are funding. | Create a table: spending category → amount → expected result. |
| Traction gap (too little data) | “Come back when you have grown.” | Show the Trajectory, not just a snapshot. |
| Weak team (no business lead) | “Who will sell the product?” | Show a hiring plan or how advisors will fill the gap. |
| No competitor slide | Investors see the founders as naive. | Show an honest comparison with the alternatives. |
| Unsupported forecasts | Investors see the projections as wishful thinking. | Build a bottom-up forecast: segment × conversion × ARPU. |

---

## 7. YC First Minute Rule — Seed Pitch Construction

> Source: Michael Seibel, YC Managing Director

**Problem:** 90% of founders build their pitch around a template (Problem → Solution → Market → Team), but investors make up their minds in the first minute.

**Method:**

1. **Lead with Impressive** — use the first slide to show what is strongest about the company:
   - If you have traction, show a growth chart with a clear time frame.
   - If the team has a strong track record, show its credentials.
   - If you have a non-obvious insight, start with it.

2. **60-Second Clarity Test:**
   - Investors should understand what you do within 60 seconds.
   - Use two sentences and one concrete example to make the point unmistakable.
   - Jargon is a red flag: it signals insecurity.

3. **Traction Must Have a Time Frame:**
   - “Grew to 10K users” tells the investor little.
   - “Grew from 0 to 10K users in 8 weeks” is impressive.
   - Momentum = traction / time.

4. **Design Principles:**
   - Legibility: Make each slide readable from 5 meters away.
   - Simplicity: Present one idea per slide.
   - Obviousness: Make each chart understandable without explanation.
   - **Clarity 100% > Accuracy 100%:** It is better to be 80% accurate and 100% clear than the reverse.

**Failure modes:**
- FM.FR.005: Template-following — the template buries the strongest point.
- FM.FR.006: Showing off complexity — jargon makes investors tune out.
- FM.FR.007: Traction without a time frame — “10K users” lacks context.

---

## 8. Bottom-Up SaaS Financial Projections

> Sources: Finro Financial, GoLimelight SaaS Forecasting Guide (2026)

**Problem:** Top-down projections ($100B TAM × 1%) do not convince seed investors in 2026. Investors want to see unit economics.

**Formula:**
```
Revenue (month M) = Σ(Cohorts) × Conversion Rate × ARPU × Retention Curve
```

**Components:**

1. **Cohort:** A group of users you acquire in the same month. At seed, model 12–24 cohorts.
2. **Conversion Rates:** Signup → Activation (40–60%) → Trial (20–40%) → Paid (10–25% in EdTech in 2026)
3. **ARPU:** $10–50 per month (B2C), $100–500 per month (B2B SMB). Model expansion with 10–20% in annual upsells.
4. **Retention Curve:** M1: 100%, M3: 60–70%, M12: 40–50%, M24: 30–40%

**2026 Benchmarks (Seed Stage <$1M ARR):**
- LTV: $500–2,000 (EdTech B2C)
- CAC payback: <12 months (excellent), <18 months (acceptable)
- Burn multiple: <1.5x (excellent), <2x (good), >3x (red flag)
- MoM growth: 15–25% (seed), 10–20% (Series A)

**Failure modes:**
- FM.FR.008: Top-down only — “$100B market × 1%” leads to immediate rejection.
- FM.FR.009: Single-line forecast — “We will grow 10x per year,” with no cohort breakdown.
- FM.FR.010: Vanity metrics — “10M users,” with no revenue per user.
- FM.FR.011: No sensitivity analysis — the forecast includes only a best-case scenario.

---

## 9. Investor Psychology (2026)

> Sources: YC, Sequoia (2026)

**What investors look for first:**
- **Traction > Deck:** ARR, users, and engagement matter more than slides.
- **Bottom-up model:** Show realistic forecasts (segment × conversion × ARPU).
- **Team credibility:** Show Domain expertise or success in a related area.
- **Problem-solution fit:** Address a clear pain point, not a nice-to-have.

**Common reasons for rejection:**
- No traction ($0 ARR at seed is a red flag in 2026)
- Top-down financials
- Vague differentiation (“AI-powered learning platform”)
- Founders selling their own shares before they can show traction. This diverts attention from the funding tranche and raises a red flag.

**Rules for an investor narrative, as distinct from an essay or vision statement:**
- Investors want to see one product, one price, one growth trend, and how you plan to use the funding in the first 6 months.
- Include the vision if it helps, but use precise figures: “$10 per month today, 500 paying customers, $60K ARR.”
- Discuss founder secondary sales after the investment shows results, not in the first deck.

### 9.1 Traction Threshold + Engagement Psychology (2025–2026)

> Sources: Top US Seed Investors 2025–2026 (derrickwhitehead.com), YC Guide to Seed Pitching, How VC Pitch Decks Really Work in 2026 (fundingblueprint.io)

**Traction Threshold.** For an EdTech or SaaS seed round, meet at least one of these thresholds:
- **$5,000 MRR**, OR
- **500 weekly active users**, OR
- **5 signed enterprise LOIs** (Letters of Intent)

Without at least one of these, the chances of raising a seed round are close to zero.

**Psychology of Engagement:**
- **2-Minute Rule** — Investors spend an average of 2 minutes and 24 seconds on a deck. They scan it rather than reading it in order.
- **Talk Ratio** — The more the investor talks, the more likely they are to invest. Invite them into the conversation instead of doing all the talking.
- **Yes/No Forcing** — A direct yes-or-no question makes it harder to defer the decision. Avoid settling for “maybe” or “let me think about it.”

**New Standard (2025).** A pitch deck alone is not enough. Top founders also provide:
1. **Brief memo** — A 1–2-page executive summary
2. **Data room** — Metrics, financials, and contracts (see §12)

**60-Second Rule.** Earn every additional minute of the investor’s attention. Lead with your strongest point rather than following the standard template. If traction is your strongest point, start there. If the team is your strongest point, start with the team.

---

## 10. Pitch Deck Structure (YC Template 2026)

12 slides (10–15 minutes):
1. **Problem:** Creators struggle with complexity.
2. **Solution:** The IWE ecosystem (methodology + Platform + community)
3. **Why now:** AI agents serve as an Exoskeleton: they strengthen thinking rather than replace it.
4. **Market:** EdTech reaches $44.5B by 2026. The niche is adult professional development.
5. **Business model:** Red Hat model (open methodology, paid Infrastructure)
6. **Traction:** 13K users, $X ARR, Y% MoM growth
7. **Product:** Digital Twin + agents + guides
8. **Competition:** Comparison matrix (see ECO.D.002)
9. **Go-to-market:** Community-led growth
10. **Financials:** Bottom-up ARR projection (3 years)
11. **Team:** Founders + advisors
12. **Ask:** $10M seed at a $16M pre-money valuation, with 18 months of runway

---

## 11. Term Sheet Essentials (Seed 2026)

- **Instrument:** SAFEs are the most common instrument. For rounds over $5M, use priced equity (see ECO.D.001).
- **Valuation:** The overall median pre-money valuation in 2026 is $16M. See §11A for the breakdown by subtype.
- **Discount:** 15–20% is typical for a SAFE.
- **Pro rata rights:** Investors want the right to participate in Series A.
- **Board:** No board seats at seed. Observer rights are acceptable.
- **Vesting:** 4 years with a 1-year cliff is standard.
- **Liquidation preference:** 1x non-participating preferred.

### 11A. Pre-Money Valuations Breakdown + Instrument Selection + Cap Table (2026)

> Sources: SAFEs vs Convertible Notes vs Priced Rounds (seedlegals.com), Seed Round Valuation 2025 Complete Guide (flowjam.com)

**Pre-Money Valuations by Subtype:**

| Subtype | Range | Cluster | Median | Notes |
|---------|-------|---------|--------|-------|
| **EdTech/SaaS (non-AI)** | $8M–$20M | $12M–$16M | ~$14M | Baseline valuation |
| **AI-Education** | $15M–$30M | — | — | AI commands a premium, but investors demand stronger traction. By 2026, the AI hype had cooled, and investors wanted real metrics. |

> The $16M figure in §11 is the overall market median. The median for non-AI EdTech is $14M. AI education commands a premium.

**SAFE vs Convertible Note vs Priced Round:**

| Parameter | SAFE | Convertible Note | Priced Round |
|-----------|------|------------------|--------------|
| Complexity | Lowest | Medium | Highest |
| Time to close | Days–weeks | Weeks | Months |
| Legal costs | $500–2K | $2K–5K | $5K–50K |
| Debt? | No | Yes (interest, maturity) | No (equity) |
| Best for | Pre-seed, <$3M | Seed <$3M | Seed >$5M, Series A+ |

**Antipattern:** An interest-bearing convertible note creates a debt overhang at conversion.

**Cap Table Best Practices (After a $10M Seed Round):**
- Founders: 60–70%
- Seed investors: 25–35%
- Employee option pool: 10–15% (set aside BEFORE the deal)

**Golden rule:**
- Founders retain **>50%** after seed.
- Founders retain **>30%** after Series A.

---

## 12. Due Diligence — What to Prepare (Seed 2025–2026)

> Sources: 4Degrees, Kruze Consulting, Papermark, StartUpNV, Zyner.io

**Principle:** Investors review six areas. They do a lighter review at seed, but you still need a data room.

### Six Areas of Review

| Area | What Investors Check | Minimum for Seed |
|------|----------------------|------------------|
| **1. Finance** | P&L, cash flow, burn rate, runway, unit economics | Bottom-up financial model + current P&L + cap table |
| **2. Product and Market** | PMF signals, retention, TAM/SAM, competitive positioning | Metrics (retention, NPS, MoM growth) + competitive matrix |
| **3. Team** | Founder-market fit, Domain expertise, organizational structure | Founder bios + advisory board + hiring plan |
| **4. Legal** | Incorporation, IP ownership, contracts, litigation | Certificate of incorporation + IP assignments + SAFEs or convertible notes |
| **5. Technology** | Architecture, scalability, security, technical debt | Architecture diagram + security baseline |
| **6. Operations** | Processes, key risks, insurance | PROCESSES.md + basic risk register |

### Data Room — Folder Structure

```
00_Intro/          — pitch deck, one-pager, executive summary
01_Corporate/      — incorporation docs, cap table, bylaws
02_Financials/     — P&L, cash flow, financial model, use of funds
03_Legal/          — SAFE/notes, IP assignments, key contracts
04_Product/        — architecture, roadmap, metrics dashboard
05_Team/           — bios, org chart, hiring plan, vesting schedules
06_Customers/      — testimonials, case studies, NPS data
07_Compliance/     — privacy policy, ToS, licenses
```

**Tools:** Notion, Google Drive, Papermark (document view analytics). At seed, a well-organized Google Drive is enough.

### Failure Modes (Due Diligence)

| Mistake | Consequence |
|---------|-------------|
| FM.FR.012: No data room before the first meeting | An investor asks for access. A 2–3-week delay stalls momentum. |
| FM.FR.013: Errors in the cap table | Errors raise a red flag, prompt deeper legal review, and can lead to rejection. |
| FM.FR.014: The company does not own its IP | This stops the deal. Investors do not close without IP assignments. |

---

## 13. Investor Outreach — Pipeline and CRM

> Sources: Visible.vc, TechStars, Prospeo, Future Ventures, HubSpot/LinkedIn Benchmark

### Investor Funnel

```
Target list (100-200)
  → Outreach / Intro (warm preferred)
    → First meeting (10-15%)
      → Follow-up / Materials shared (50-60% of meetings)
        → Due diligence (20-30% of follow-ups)
          → Term sheet (30-50% of DD)
            → Close (80-90% of term sheets)
```

**Key benchmark:** 5–10% conversion from target list to close. To close with one investor, aim for 10–20 first meetings and 100+ contacts in the pipeline.

### Pipeline Stages (CRM)

| Stage | Action | Typical Timing |
|-------|--------|----------------|
| **1. Research** | Build a list of 100–200 prospects. Filter by stage, sector, typical investment size, and geography. | 1–2 weeks |
| **2. Warm intro** | Ask for introductions through mutual contacts, portfolio companies, or LinkedIn. | Top priority: conversion is 3–5x higher than with cold outreach. |
| **3. Cold outreach** | Send a personalized, three-sentence email: what you do, your traction, and your ask. | Response rate: 5–10% |
| **4. First meeting** | Allow 30 minutes. Aim for a second meeting, not a close. | — |
| **5. Follow-up** | Send materials (deck, one-pager, metrics) within 24 hours. | — |
| **6. Deep dive** | Allow 60 minutes for a product demo and a closer look at the financial model and team. | — |
| **7. Due diligence** | Open the data room, answer questions, and arrange reference calls. | 2–6 weeks |
| **8. Term sheet** | Negotiate terms. | 1–2 weeks |
| **9. Close** | Finalize the legal documents. | 2–4 weeks |

### CRM for a Seed-Stage Startup

| Tool | Best For | Price |
|------|----------|-------|
| Google Sheets / Notion | Pre-seed, <50 contacts | Free |
| OpenVC CRM | Seed, fundraising-focused | Free |
| Visible.vc | Seed and later, investor updates and pipeline management | $50+ per month |
| HubSpot Startup | Scaling companies that need a full CRM | Free for startups |

### Failure Modes (Outreach)

| Mistake | Consequence |
|---------|-------------|
| FM.FR.015: Bulk email without personalization | You gain a reputation for spam and get 0% conversion. |
| FM.FR.016: No plan for warm introductions | Conversion with cold outreach alone is one-third to one-fifth the rate for warm introductions. |
| FM.FR.017: Fewer than 50 contacts in the pipeline | At typical conversion rates, the pipeline is too small to close the round. |
| FM.FR.018: No follow-up within 24 hours | Investor interest declines exponentially. |

---

## 14. Case Studies: EdTech Seed Rounds, 2024–2026

> Sources: Reach Capital, DreamXWeb, TechCrunch, Crunchbase

### Benchmark: Average EdTech Seed Round

| Metric | 2024 | 2025–2026 |
|--------|------|-----------|
| Average seed round (non-AI) | ~$4M | ~$4–5M |
| Average seed round (AI-native) | ~$7.8M | ~$8–10M |
| Post-money valuation | $16–20M | $20–30M (AI-native) |

### Case Studies

**Speak** (AI language learning)
- OpenAI-backed, with a $1B valuation in December 2024
- 10M+ registered users and 1B+ sentences spoken to the AI
- 95% accuracy in error detection
- Lesson: Voice-first AI and measurable outcomes support a premium valuation.

**MagicSchool AI** (K–12 AI tools)
- Started as a Replit prototype and raised $45M in 2025.
- Fastest-growing K–12 EdTech company
- Lesson: A fast MVP drives teacher adoption, and funding follows traction.

**Jotit** (handwriting + digital learning)
- Raised a $10M seed round in 2025, led by Owl Ventures.
- Niche product that combines handwriting recognition and learning
- Lesson: A niche focus and a strong lead investor help close a seed round.

**Duolingo** (public-company benchmark)
- $1B+ ARR (2025), 50M daily active users, and 11.5M paying subscribers
- Added 148 AI-powered courses in April 2025.
- Lesson: Gamification, AI, and a large free tier can support profitability even at 2% conversion.

### Patterns in Successful EdTech Seed Rounds, 2024–2026

1. **AI-native > AI-enhanced:** Products built around AI, rather than adding it as a Feature, command twice the valuation.
2. **Measurable outcomes:** Track retention, learning gains, and time to Competency rather than vanity metrics.
3. **Teacher and learner adoption first:** Build traction through word of mouth rather than paid marketing.
4. **Start in a niche, then expand:** Start with a narrow focus and expand after you establish PMF.

---

## 15. EdTech-Specific Requirements (2026)

> Sources: Qubit Capital, Educate-Me, WeAreFounders, Data-Mania

### 15.1. Pedagogical Market Fit (PMF-edu) Is Essential

In 2026, EdTech investors use external learning scientists to assess product effectiveness. Startups that cannot demonstrate effectiveness face a **30–50% valuation discount**.

**What you need:**
- Pre- and post-tests with a control group
- Measurable learning outcomes, not engagement metrics
- Pilot results: participant count, percentage skill gain, and retention rate
- Teacher or instructor testimonials backed by qualitative and quantitative evidence

**Distinction:** PMF-edu ≠ PMF. See ECO.D.007.

### 15.2. Fundraising Timing — Seasonality

EdTech investors do most of their deals in **Q3, Q4, and early Q1** (July through December, plus January).

**Tactic:** Start outreach at least **8 months before you run out of cash** to catch peak dealmaking periods.

### 15.3. 2026 Trends: AI + Workforce Upskilling

Investors prioritize:
- **AI integration** (AI that improves learning outcomes, not a ChatGPT wrapper)
- **Job-Aligned Workforce Upskilling** (corporate training and reskilling)
- **Active Learning** (deliberate Practice, not content consumption)

### 15.4. Seed and Series A Stay Strong as Mega-Rounds Cool

Global EdTech VC funding stabilizes at $12.6B in 2026. Seed and Series A remain strong for companies with sound fundamentals. Mega-rounds ($50M+) have cooled.

---

## 16. EdTech Unit Economics — Benchmarks (2026)

> Sources: WeAreFounders, Data-Mania, Averi.AI, Proven SaaS

| Metric | EdTech 2026 | SaaS Average | Notes |
|--------|-------------|--------------|-------|
| **Monthly churn** | 9.6% | 3–5% | Highest among SaaS verticals (38x the enterprise rate of 0.25%) |
| **NRR** | >106% | >110% | NRR above 106% correlates with 2.5x faster growth. |
| **Expansion revenue** | 40% of new ARR | 30% | Key to growth when churn is high |
| **CAC** | $1,143 average | $800–1,200 | Best-in-class education benchmark: $42 with a 3.8-month payback |
| **LTV:CAC** | >3:1 | >3:1 | Healthy |
| **CAC payback** | 6.8 months (median) | 12 months | A 3.8-month payback in the education segment means faster profitability. |
| **Visitor-to-trial conversion** | 10.3% | 7–10% | EdTech-specific benchmark |
| **Seed → Series A progression** | 12% (2023) | — | Down from 41% in 2020. Evidence matters more than potential. |

**Failure modes:**
- FM.FR.019: Ignoring 9.6% churn in the financial model leads to unrealistic forecasts.
- FM.FR.020: Without an expansion revenue strategy, churn erodes growth.

---

## 17. TODO

- [ ] Method: Term sheet negotiation tactics
- [ ] Method: Monthly or quarterly investor update Template
- [x] ~~SOTA: Updated EdTech funding data for Q1 2026~~ → §15 + §16

---

> Reference Template: `SPF/pack-template/03-methods/_method-card-template.md`.

