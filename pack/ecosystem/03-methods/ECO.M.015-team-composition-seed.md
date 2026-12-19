---
created: 2026-03-24
id: ECO.M.015
last_updated: 2026-07-23
related:
- ECO.M.016
- ECO.SOTA.007
s2r_families:
- F9
status: active
title: Team Composition for Seed-Stage Startup
type: method
---

# ECO.M.015: Team Composition for Seed-Stage Startup

> **Purpose:** A method for deciding whom to hire at the seed stage, in what order, and what to look for in each hire.

---

## 1. Principle

At the seed stage, each new hire accounts for about 20% of the company. Hiring determines the team's speed, culture, and direction. A bad hire at this stage can threaten the company's survival.

**2025–2026 principle:** Runway is limited, so every hire matters. Think 12–18 months ahead and hire people who can grow into future roles.

---

## Forces

_(Optional)_ What competing pressures does the method balance?

| Force | Tension |
|-------|---------|
| Headcount growth ↔ culture and coordination costs | §2, “Build the core team,” calls for filling five roles quickly. But hiring too fast leads to FM.TC.001. |
| Using AI to stay lean ↔ hiring to fill gaps | §4, “SOTA 2026,” estimates that one engineer using AI can match the output of two or three. This lets the team stay small longer, but the pressure to hire someone for every gap remains strong (see FM.TC.006). |
| Enough seniority to take ownership ↔ too much seniority for seed-stage work | §3 looks for “Growth potential”: enough experience to own the work and a willingness to do it directly. The line between that profile and the corporate VP or C-level anti-pattern in §3, “What to avoid,” is thin. |

## 2. The First Five Hires

> The order depends on the skills and roles the founders already cover.

### Priority 1: Fill the most critical gap

| If the founder is... | First hire |
|------|-------------|
| Technical (can code full-time) | First nontechnical hire (marketing or sales) |
| Nontechnical | **Engineer #1** (the most critical hire) |
| Solo | **Co-founder** or senior generalist |

### Priorities 2–5: Build the core team

| # | Role | Profile | Why |
|---|------|---------|-------|
| 2 | **Engineer #2** | Full-stack, focused on shipping | Parallel development and code review |
| 3 | **Growth / Marketing** | T-shaped, with content and analytics skills | Inbound pipeline, SEO, and community |
| 4 | **Product / Design** | UX researcher and designer | User interviews, prototypes, and design system |
| 5 | **Ops / CS** | Generalist with a focus on processes | Customer success, operations, and coordination across roles |

### Sales vs. Marketing: Decision Rule

- **ACV >$50K** (enterprise sales cycle with multiple demos) → Hire a **Salesperson** first
- **ACV <$10K** (self-service signup with a credit card) → Hire for **Marketing** first

---

## 3. Seed-Stage Hiring Profile

### What to look for

| Quality | Why it matters |
|----------|----------------|
| **Execution-oriented** | Hire people who can deliver results right away, not people who only discuss ideas. |
| **Comfortable with ambiguity** | The team has no established processes or Roadmap. New hires need to figure out what to do as they go. |
| **T-shaped** | Deep expertise in one area and enough breadth to cover others. |
| **Mission-aligned** | Startup work is hard and takes time. Motivation helps people stay. |
| **Growth potential** | Look for team lead or director-level experience: enough to take ownership, with a willingness to do hands-on work. |

### What to avoid

| Anti-pattern | Why it is risky |
|-------------|---------------|
| Corporate VP or C-level executive | They expect resources and processes the startup does not have. |
| “Idea person” who does not execute | Ideas are plentiful. People who can act on them are scarce. |
| Narrow specialist | Seed-stage teams need generalists. |
| Culture fit without the necessary skills | A good culture fit does not make up for skill gaps. The team moves more slowly. |

---

## 4. Hiring Models

| Model | When to use it | Cost | Risk |
|--------|-------|-----------|------|
| **Full-time** | Core roles (engineering, product) | High (salary and equity) | Low (strong commitment) |
| **Fractional** | Specialist roles (recruiting, CFO, legal) | Medium (hourly) | Medium |
| **Contract** | Short bursts of work (design Sprint, content) | Medium | Medium (no ongoing ownership) |
| **AI-augmented** | Repetitive tasks (code generation, content, analytics) | Low | Low (AI supports people rather than replacing them) |

### SOTA 2026: AI as a “team member”

With tools like Claude Code, Cursor, and Copilot, one engineer can match the output of two or three. This means:
- The team can stay lean longer (2–3 engineers instead of 5–7).
- The team can make its first nonengineering hires sooner.
- Fractional support plus AI can be a better choice than a mediocre full-time hire.

---

## 5. Seed-Stage Organizational Structure

```
Founder(s)
├── Engineering (2-3)
├── Growth/Marketing (1)
├── Product/Design (1, often a founder)
└── Ops/CS (1, often a founder)
```

**No dedicated roles:** No managers, HR, QA, or DevOps. Engineers cover QA and DevOps with CI/CD and AI.
**Decisions:** The founder handles anything they do not delegate and leads decision-making.

---

## 6. Application to IWE

| Role | Current coverage | Need |
|------|---------|------------|
| Founder/Strategist | Founder | ✅ |
| Engineering | AI-augmented (Claude Code) | ⚠️ Engineer #1 when scaling |
| Community/Ops | Club and bot | ⚠️ Community manager as the community grows |
| Content/Growth | Founder-led | ⚠️ Content/growth hire at go-to-market |
| Product/UX | Founder-led | Later (Series A) |

---

## Bias-Annotation

_(Optional)_ Where does the Practitioner's attention tend to drift? `## 7. Failure modes` covers what can go wrong. This section covers what the Practitioner tends to overlook.

| Bias | Direction of distortion |
|------|--------------------------|
| Treating hiring as progress in itself | Attention shifts to “Who should we hire next?” (§2) and away from “Do we need another person if AI can help?” (§4). The team fills the role before testing the alternative. |
| Overvaluing pedigree and undervaluing comfort with ambiguity | A resume or a big-name employer is easier to assess at a glance than “Comfortable with ambiguity” (§3). Attention shifts to the visible status marker. |
| Overvaluing hiring speed and undervaluing the equity structure | Attention shifts from “What does the new hire get?” (§7, FM.TC.004) to “How do we fill the role faster?” |

---

## 7. Failure modes

| ID | Mistake | Consequence |
|----|--------|-------------|
| FM.TC.001 | Hire too many people too fast | Higher burn rate, higher coordination costs, and a weaker culture |
| FM.TC.002 | Hire someone too senior (such as a VP from a large company) | Expectations do not match reality, so the hire leaves quickly |
| FM.TC.003 | Hire only friends | Skill gaps, groupthink, and avoidance of difficult conversations |
| FM.TC.004 | Offer no equity to early hires | Early hires have no stake in the outcome, which fosters a mercenary culture |
| FM.TC.005 | Hire before product-market fit | The team scales what does not work |
| FM.TC.006 | Ignore what AI can help with | The team hires twice as many people as it needs with AI support |

---

> Method card format: `SPF/pack-template/03-methods/_method-card-template.md`.

