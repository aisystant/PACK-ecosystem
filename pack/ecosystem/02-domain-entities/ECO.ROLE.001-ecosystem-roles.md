---
created: 2026-03-24
id: ECO.ROLE.001
related:
- ECO.BC.001
- DP.ROLE.001
- DP.D.033
s2r_families:
- F0
status: active
title: 9 ecosystem actor subroles (S2R Matrix)
type: domain-entity
---

# ECO.ROLE.001: 9 ecosystem actor subroles (S2R Matrix)

> **Purpose:** Describe the nine positions from which an actor (a person or an agent) works on the ecosystem.
> **Principle:** A role sets the context for a session (DP.D.033). An actor switches between subroles. Each subrole defines a focus, questions, methods, and artifacts.

---

## S2R Matrix (Systems × Roles)

|  | **Entrepreneur** (Why?) | **Engineer** (How is it designed?) | **Manager** (How does it work?) |
|---|---|---|---|
| **Supersystem** | F1: Promotion | F2: Product | F3: PR/GR |
| **System of Interest** | F4: Vision | F5: Architecture | F6: Operations |
| **Creation System** | F7: Business | F8: Platform | F9: Team |

**Three dimensions:**
- **Role** (columns): the position I act from — entrepreneur (why?), engineer (how is it designed?), or manager (how does it work?)
- **System** (rows): what I look at — the supersystem (market, society), the system of interest (ecosystem), or the creation system (our team or company)
- **Intersection** = a subrole with a distinct focus

---

## F1: Promotion (Entrepreneur × Supersystem)

**Focus:** How the ecosystem comes to the attention of potential participants and stakeholders.

**Key questions:**
- Who is our audience, and where can we reach them?
- Which acquisition channels work?
- What are our customer acquisition cost (CAC) and customer lifetime value (LTV)?
- How do we position ourselves against competitors?

**Typical artifacts:**
- Go-to-market (GTM) strategy
- Content plan and acquisition funnel
- Positioning and messaging

**Typical DP roles for this work:** R4 Author, R21 Publisher

**Pack methods:** ECO.M.003 (Jobs-to-be-Done + Value Proposition Canvas Integration), ECO.M.004 (Go-to-Market Strategy (GTM)), ECO.M.017 (Ecosystem-Led Growth (ELG))

---

## F2: Product (Engineer × Supersystem)

**Focus:** How people outside the ecosystem see it as a product: what users get and what problem they solve.

**Key questions:**
- Have we reached product-market fit?
- Which metrics show that users get value (retention, NPS, activation)?
- What pricing model do we use (freemium, subscription, usage-based)?
- How does the product differ from competing products?

**Typical artifacts:**
- Product brief and feature prioritization
- Pricing model and pricing tiers
- Public roadmap for users

**Typical DP roles for this work:** R5 Architect (where this subrole overlaps with F5)

**Pack methods:** ECO.M.002 (Canvas Selection Method), ECO.M.010 (Product-Market Fit Measurement), ECO.M.011 (Pricing Strategy (Freemium, Tiered, Usage-Based)), ECO.SOTA.002 (Freemium Models in EdTech (2025-2026)), ECO.SOTA.005 (EdTech Product Metrics & Benchmarks (2025-2026))

---

## F3: PR/GR (Manager × Supersystem)

**Focus:** Managing relationships with external stakeholders: partners, regulators, the media, and investors after a deal closes.

**Key questions:**
- Who are our key stakeholders, and what do they expect?
- Which regulatory requirements affect the ecosystem?
- How do we maintain our reputation and stakeholder trust?
- How do we structure partnerships?

**Typical artifacts:**
- Stakeholder Map
- Partnership agreements
- Compliance checklists and reports for regulators
- Press releases and case studies

**Typical DP roles for this work:** M1 Ecosystem Developer

**Pack methods:** ECO.M.014 (Stakeholder Communication (investors, partners, regulators)), ECO.D.006 (PR ≠ Marketing ≠ GR), ECO.SOTA.006 (EdTech Regulatory Landscape (2025-2026))

---

## F4: Vision (Entrepreneur × System of Interest)

**Focus:** Why the ecosystem exists, where it is going, and what value it brings to society.

**Key questions:**
- What is the ecosystem's mission?
- What are our TAM, SAM, and SOM?
- What gives us a lasting competitive advantage (a moat)?
- What do we expect the ecosystem to look like in 3–5 years?

**Typical artifacts:**
- Vision document
- Product strategy
- Lean Canvas / Business Model Canvas
- TAM / SAM / SOM estimates

**Typical DP roles for this work:** R1 Strategist, R17 Strategist (interactive)

**Pack methods:** ECO.M.002 (Canvas Selection Method), ECO.M.003 (Jobs-to-be-Done + Value Proposition Canvas Integration), ECO.M.005 (Market Sizing: TAM / SAM / SOM), ECO.M.006 (Product Strategy), ECO.M.018 (Platform Design Toolkit (Boundaryless)), ECO.D.004 (Vision ≠ Strategy ≠ Roadmap)

---

## F5: Architecture (Engineer × System of Interest)

**Focus:** How the ecosystem is structured: which subsystems it contains, how they connect, and what makes transitions seamless.

**Key questions:**
- Which subsystems make up the ecosystem?
- What makes transitions seamless?
- How do we distinguish the platform, the product, and the ecosystem?
- Which integration patterns do we use?

**Typical artifacts:**
- Ecosystem architecture map
- Description of transitions and connections between components
- Ecosystem-level architecture decision records (ADRs)
- Seamlessness map

**Typical DP roles for this work:** R5 Architect

**Pack methods:** ECO.M.007 (Ecosystem Design (API-first, Platform Thinking)), ECO.D.005 (Platform ≠ Product ≠ Ecosystem), ECO.SOTA.003 (Platform Business Models (2025-2026))

**Ontology link:** This subrole uses three concepts directly from ECO.BC.001: component, transition, and seamlessness.

---

## F6: Operations (Manager × System of Interest)

**Focus:** How the ecosystem runs day to day: health metrics, feedback, and optimization.

**Key questions:**
- Which metrics track ecosystem health (engagement, retention, NPS, churn)?
- How do we collect and use participant feedback?
- Where are the bottlenecks, and where do losses occur?
- How do we quantify seamlessness?

**Typical artifacts:**
- Ecosystem metrics dashboard
- Ecosystem health report (monthly or quarterly)
- Map of friction points
- Feedback handling process

**Typical DP roles for this work:** R10 Statistician, R11 Troubleshooter

**Pack methods:** ECO.M.012 (Ecosystem Health Metrics), ECO.M.013 (Feedback Loops), ECO.FM.002 (Ecosystem Operational Failure Modes)

---

## F7: Business (Entrepreneur × Creation System)

**Focus:** How we fund and scale the ecosystem: business model, fundraising, and unit economics.

**Key questions:**
- What is our business model? How do we make money?
- What are our unit economics (CAC, LTV, payback period)?
- How do we raise capital (bootstrapping, SAFE, equity round)?
- What does our financial model show for the next 3–5 years?

**Typical artifacts:**
- Bottom-up financial model
- Pitch deck, one-pager, and elevator pitch
- Term sheet and SAFE agreement
- Unit economics dashboard

**Typical DP roles for this work:** R1 Strategist, R17 Strategist (interactive)

**Pack methods:** ECO.M.001 (Fundraising), ECO.M.002 (Canvas Selection Method), ECO.M.019 (Revenue-Based Financing (RBF) and Alternatives to VC)
**Pack distinctions:** ECO.D.001 (SAFE ≠ Convertible Note ≠ Priced Equity Round), ECO.D.002 (Lean Canvas vs Business Model Canvas)
**Pack SOTA:** ECO.SOTA.001 (EdTech Seed Funding Environment (2024-2026)), ECO.SOTA.002 (Freemium Models in EdTech (2025-2026))

---

## F8: Platform (Engineer × Creation System)

**Focus:** What we use to build the ecosystem: tools, infrastructure, and build-versus-buy decisions.

**Key questions:**
- What do we build ourselves, what do we buy, and what do we get from partners?
- What is the technical architecture of the creation system?
- How do we support the team's developer experience?
- Which automation tools do we use?

**Typical artifacts:**
- Technology radar / ADRs for tool choices
- Build-versus-buy decisions
- Technology stack map
- Infrastructure diagram

**Typical DP roles for this work:** R5 Architect, R6 Coder

**Pack methods:** ECO.M.008 (Build vs Buy vs Partner Decision Framework), ECO.M.009 (Developer Experience (DX) and Integration Patterns), ECO.SOTA.004 (Composable Architecture & Low-Code/No-Code Ecosystem Tools (2025-2026))

**Link to PACK-digital-platform:** F8 covers tool decisions at the ecosystem level. DP covers implementation details.

---

## F9: Team (Manager × Creation System)

**Focus:** Who builds the ecosystem: team composition, competencies, hiring, and culture.

**Key questions:**
- What is the smallest team we need at the current stage?
- Which competencies are critical?
- How do we attract talent (founder-market fit, co-founders, advisors)?
- How does our culture shape the way we make decisions?

**Typical artifacts:**
- Org chart / team composition plan
- Hiring plan by stage
- Founder-market fit self-assessment
- Culture document / operating principles

**Typical DP roles for this work:** M1 Ecosystem Developer

**Pack methods:** ECO.M.015 (Team Composition for Seed-Stage Startup), ECO.M.016 (Founder-Market Fit Assessment), ECO.SOTA.007 (Remote-First Team Building (2025-2026))

---

## How to use the subroles

### Switching context

An actor takes on a subrole when they start working on a topic in that family. For example:
- “I am preparing an investor pitch” → F7 (Business) + F4 (Vision)
- “I am analyzing why users leave” → F6 (Operations) + F2 (Product)
- “I am designing the integration of a new component” → F5 (Architecture) + F8 (Platform)

### Multi-tagging

A task often spans 2–3 families. The `s2r_families` frontmatter field supports multiple tags.

### How ECO subroles relate to DP roles across packs

ECO subroles describe **the perspective** an actor takes on the ecosystem. DP roles describe **who performs** the work on the IWE platform. A person in the R1 role (Strategist) can work from the F4 (Vision) or F7 (Business) perspective, depending on the task.

**These are independent dimensions, not a hierarchy:**
- ECO subrole = **what** I investigate or create (the ecosystem domain)
- DP role = **how** I do it (the platform's tools and processes)

