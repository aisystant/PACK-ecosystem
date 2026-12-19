---
created: 2026-03-24
id: ECO.M.015
last_updated: 2026-07-23
related:
- ECO.M.016
- ECO.SOTA.007
s2r_families:
- F9
source: Andrew Chen Seed Team, Dover First 5 Hires 2026, Dover Seed Hiring 2025, DBB
  MVP Team Guide, Octopus Ventures Pre-Seed Teams, Dover Hiring Trends 2026
status: active
title: Team Composition for Seed-Stage Startup
type: method
---

# ECO.M.015: Team Composition for Seed-Stage Startup

> **Purpose:** A method for deciding whom to hire at the seed stage, in what order, and what to look for in each candidate.

---

## 1. Principle

At the seed stage, each new team member accounts for roughly 20% of the company. Hiring shapes the team's speed, culture, and direction. A bad hire at this stage can put the company at risk.

**2025–2026 principle:** Runway is limited, so every hire counts. Think 12–18 months ahead and hire people who can grow into future roles.

---

## Forces

_(Optional) The competing pressures this method balances._

| Force | Tension |
|-------|---------|
| Rapid headcount growth ↔ culture and coordination costs | §2, "Build the core team," calls for filling five roles quickly. But hiring too fast leads to FM.TC.001. |
| AI leverage for a lean team ↔ pressure to hire for every gap | §4 notes that in 2026, one engineer using AI can produce the output of two or three. This lets the team stay small longer, but the pressure to hire someone for every gap remains strong (see FM.TC.006). |
| Senior enough to take ownership ↔ too senior for seed-stage work | §3 calls for candidates with growth potential who can take ownership and still do hands-on work. The line between that profile and the corporate VP or C-level anti-pattern is thin (see §3, "What NOT to look for"). |

## 2. The first five hires

> The order depends on the skills the founders already bring.

### Priority 1: Fill the biggest gap

| If the founder is... | First hire |
|------|-------------|
| Technical (can code full-time) | First non-technical hire (marketing or sales) |
| Non-technical | **Engineer #1** (the most critical hire) |
| Solo | **Co-founder** or senior generalist |

### Priorities 2–5: Build the core team

| # | Role | Profile | Why |
|---|------|---------|-------|
| 2 | **Engineer #2** | Full-stack, focused on shipping | Parallel development, code review |
| 3 | **Growth / Marketing** | T-shaped, with content and analytics skills | Inbound pipeline, SEO, community |
| 4 | **Product / Design** | UX researcher and designer | User interviews, prototyping, design system |
| 5 | **Ops / CS** | Process-oriented generalist | Customer success, operations, cross-team coordination |

### Sales vs Marketing: decision rule

- **ACV >$50K** (enterprise, sales cycle with multiple demos) → **Salesperson** first
- **ACV <$10K** (self-serve, credit card signup) → **Marketing** first

---

## 3. Seed-stage hiring profile

### What to look for

| Quality | Why it matters |
|----------|----------------|
| **Execution-oriented** | The team needs people who deliver results right away, not people who only discuss ideas. |
| **Comfortable with ambiguity** | There are no established processes or Roadmap. The hire needs to figure out what to do. |
| **T-shaped** | Deep expertise in one area and enough breadth to cover others. |
| **Mission-aligned** | Startup work is hard and takes time. Commitment to the mission helps people stay. |
| **Growth potential** | Look for team lead or director potential: enough experience to take ownership and a willingness to do hands-on work. |

### What NOT to look for

| Anti-pattern | Why it is risky |
|-------------|---------------|
| Corporate VP or C-level executive | Expects resources and processes the startup does not have. |
| "Idea person" who does not execute | Ideas are plentiful. People who can execute are scarce. |
| Specialist only | Seed-stage teams need generalists. |
| Culture fit alone (without the required Skills) | Good people still work slowly if they lack the Skills for the role. |

---

## 4. Hiring models

| Model | When to use it | Cost | Risk |
|--------|-------|-----------|------|
| **Full-time** | Core roles (engineering, product) | High (salary + equity) | Low (strong commitment) |
| **Fractional** | Specialized work (recruiting, CFO, legal) | Medium (hourly) | Medium |
| **Contract** | Short bursts of work (design sprint, content) | Medium | Medium (no ongoing ownership) |
| **AI-augmented** | Repetitive tasks (code generation, content, analytics) | Low | Low (AI supports people rather than replacing them) |

### SOTA 2026: AI as a "team member"

With AI tools such as Claude Code, Cursor, and Copilot, one engineer can produce the output of two or three. This means:
- The team can stay lean longer (two or three engineers instead of five to seven).
- The team can make its first non-engineering hires sooner.
- A fractional hire supported by AI can outperform a mediocre full-time hire.

---

## 5. Seed-stage team structure

```
Founder(s)
├── Engineering (2-3)
├── Growth/Marketing (1)
├── Product/Design (1, often the founder)
└── Ops/CS (1, often the founder)
```

**No dedicated roles:** No managers, HR, QA, or DevOps. Engineers cover QA and DevOps with CI/CD and AI.
**Decisions:** The founder handles everything they do not delegate and leads decision-making.

---

## 6. Application to IWE

| Role | Current setup | Need |
|------|---------|------------|
| Founder/Strategist | Founder | ✅ |
| Engineering | AI-augmented (Claude Code) | ⚠️ Engineer #1 when scaling |
| Community/Ops | Club and bot | ⚠️ Community manager as the community grows |
| Content/Growth | Founder-led | ⚠️ Content/growth hire when GTM starts |
| Product/UX | Founder-led | Later (Series A) |

---

## Bias-Annotation

_(Optional) Where the Practitioner's attention tends to drift. This section does not duplicate `## 7. Failure modes`: that section covers what goes wrong, while this one covers where attention drifts._

| Bias | Direction of distortion |
|------|--------------------------|
| Treating hiring itself as progress | Attention shifts to "Who should we hire next?" (§2) and away from "Do we need another person if we can use AI?" (§4). The team fills the role before testing the alternative. |
| Overvaluing pedigree and undervaluing comfort with ambiguity | A candidate's résumé or a recognizable employer (BigCo) is easier to assess at a glance than their ability to work with ambiguity (§3). Attention shifts to the visible status marker. |
| Overvaluing speed and undervaluing the equity structure | Attention shifts from "What does the new hire get?" (§7, FM.TC.004) to "How can we fill the role faster?" |

---

## 7. Failure modes

| ID | Mistake | Consequence |
|----|--------|-------------|
| FM.TC.001 | Hire too many too fast | Higher burn rate and coordination costs, weaker culture |
| FM.TC.002 | Hire too senior (VP from BigCo) | Expectations do not match reality, and the hire leaves quickly |
| FM.TC.003 | Hire only friends | Skill gaps, groupthink, and avoidance of hard conversations |
| FM.TC.004 | No equity for early hires | Hires have no stake in the outcome, which fosters a mercenary culture |
| FM.TC.005 | Hire before PMF | The team scales what does not work |
| FM.TC.006 | Ignore AI leverage | The team doubles its headcount when the current team plus AI is enough |

