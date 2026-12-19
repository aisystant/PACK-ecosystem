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

> **Purpose:** Describe nine positions from which an actor (a person or an agent) works on the ecosystem.
> **Principle:** Role = context for a Session (DP.D.033). An actor switches between subroles. Each subrole defines a focus, questions, Methods, and Artifacts.

---

## S2R Matrix (Systems × Roles)

|  | **Entrepreneur** (Why?) | **Engineer** (How is it designed?) | **Manager** (How does it operate?) |
|---|---|---|---|
| **Supersystem** | F1: Promotion | F2: Product | F3: PR/GR |
| **System of Interest** | F4: Vision | F5: Architecture | F6: Operations |
| **Creation System** | F7: Business | F8: Platform | F9: Team |

**Three parts of the matrix:**
- **Role** (columns): Which position do I act from? Entrepreneur (why?), Engineer (how is it designed?), or Manager (how does it operate?).
- **System** (rows): What do I look at? The Supersystem (the market and society), the System of Interest (the ecosystem), or the Creation System (our team or company).
- **Intersection** = a subrole with a distinct focus

---

## F1: Promotion (Entrepreneur × Supersystem)

**Focus:** How the ecosystem reaches prospective participants and Stakeholders.

**Key questions:**
- Who is our audience, and where can we reach them?
- Which acquisition channels work?
- What are our customer acquisition cost (CAC) and customer lifetime value (LTV)?
- How do we position ourselves against competitors?

**Typical Artifacts:**
- Go-to-market strategy
- Content plan and acquisition funnel
- Positioning and messaging

**Typical DP Roles for this work:** R4 Author, R21 Publisher

**Pack Methods:** ECO.M.003 (Jobs-to-be-Done + Value Proposition Canvas Integration), ECO.M.004 (Go-to-Market Strategy (GTM)), ECO.M.017 (Ecosystem-Led Growth (ELG))

---

## F2: Product (Engineer × Supersystem)

**Focus:** How people outside the ecosystem see it as a product: what users get and what Problem the product solves.

**Key questions:**
- Does the product have product-market fit?
- Which metrics demonstrate value (retention, NPS, activation)?
- What pricing model do we use (freemium, subscription, usage-based)?
- How does the product differ from competing products?

**Typical Artifacts:**
- Product brief and Feature priorities
- Pricing model and pricing tiers
- Public-facing Roadmap for users

**Typical DP Roles for this work:** R5 Architect (at the intersection with F5)

**Pack Methods:** ECO.M.002 (Canvas Selection Method), ECO.M.010 (Product-Market Fit Measurement), ECO.M.011 (Pricing Strategy (Freemium, Tiered, Usage-Based)), ECO.SOTA.002 (Freemium Models in EdTech (2025-2026)), ECO.SOTA.005 (EdTech Product Metrics & Benchmarks (2025-2026))

---

## F3: PR/GR (Manager × Supersystem)

**Focus:** Managing relationships with external Stakeholders: partners, regulators, the media, and investors after a deal closes.

**Key questions:**
- Who are the key Stakeholders, and what do they expect?
- Which regulatory Requirements affect the ecosystem?
- How do we maintain our reputation and earn trust?
- How do we structure our partnerships?

**Typical Artifacts:**
- Stakeholder map
- Partnership agreements
- Compliance checklists and reports for regulators
- Press releases and case studies

**Typical DP Roles for this work:** M1 Ecosystem Developer

**Pack Methods:** ECO.M.014 (Stakeholder Communication (investors, partners, regulators)), ECO.D.006 (PR ≠ Marketing ≠ GR), ECO.SOTA.006 (EdTech Regulatory Landscape (2025-2026))

---

## F4: Vision (Entrepreneur × System of Interest)

**Focus:** Why the ecosystem exists, where it is heading, and what value it brings to society.

**Key questions:**
- What is the ecosystem's mission?
- What are our TAM, SAM, and SOM?
- What gives us a lasting strategic advantage (a moat)?
- What do we expect the ecosystem to look like in 3–5 years?

**Typical Artifacts:**
- Vision document
- Product strategy
- Lean Canvas / Business Model Canvas
- TAM / SAM / SOM estimates

**Typical DP Roles for this work:** R1 Strategist, R17 Strategist (interactive)

**Pack Methods:** ECO.M.002 (Canvas Selection Method), ECO.M.003 (Jobs-to-be-Done + Value Proposition Canvas Integration), ECO.M.005 (Market Sizing: TAM / SAM / SOM), ECO.M.006 (Product Strategy), ECO.M.018 (Platform Design Toolkit (Boundaryless)), ECO.D.004 (Vision ≠ Strategy ≠ Roadmap)

---

## F5: Architecture (Engineer × System of Interest)

**Focus:** How the ecosystem is structured: which Subsystems make up the ecosystem, how they connect, and what makes Transitions seamless.

**Key questions:**
- Which Subsystems make up the ecosystem?
- How do we make Transitions seamless?
- How do we distinguish the Platform, the product, and the ecosystem?
- Which Integration patterns do we use?

**Typical Artifacts:**
- Ecosystem Architecture map
- Description of Transitions and connections between Components
- Ecosystem-level Architecture Decision Records (ADRs)
- Seamlessness map

**Typical DP Roles for this work:** R5 Architect

**Pack Methods:** ECO.M.007 (Ecosystem Design (API-first, Platform Thinking)), ECO.D.005 (Platform ≠ Product ≠ Ecosystem), ECO.SOTA.003 (Platform Business Models (2025-2026))

**Link to the Ontology:** F5 uses three concepts from ECO.BC.001 directly: Component, Transition, and Seamlessness.

---

## F6: Operations (Manager × System of Interest)

**Focus:** How the ecosystem operates day to day: health metrics, feedback, and Optimization.

**Key questions:**
- Which metrics show ecosystem health (engagement, retention, NPS, churn)?
- How do we collect feedback from participants?
- Where are the bottlenecks, and where do we lose participants?
- How do we quantify Seamlessness?

**Typical Artifacts:**
- Ecosystem metrics dashboard
- Monthly or quarterly ecosystem health report
- Map of friction points
- Process for handling feedback

**Typical DP Roles for this work:** R10 Statistician, R11 Tuner

**Pack Methods:** ECO.M.012 (Ecosystem Health Metrics), ECO.M.013 (Feedback Loops), ECO.FM.002 (Ecosystem Operational Failure Modes)

---

## F7: Business (Entrepreneur × Creation System)

**Focus:** How we fund and scale the ecosystem: the business model, fundraising, and unit economics.

**Key questions:**
- What is our business model? How do we earn revenue?
- What are our unit economics (CAC, LTV, payback period)?
- How do we raise capital (bootstrapping, SAFE, equity round)?
- What does our financial model project for the next 3–5 years?

**Typical Artifacts:**
- Bottom-up financial model
- Pitch deck, one-pager, and elevator pitch
- Term sheet and SAFE agreement
- Unit economics dashboard

**Typical DP Roles for this work:** R1 Strategist, R17 Strategist (interactive)

**Pack Methods:** ECO.M.001 (Fundraising), ECO.M.002 (Canvas Selection Method), ECO.M.019 (Revenue-Based Financing (RBF) and Alternatives to VC)
**Pack Distinctions:** ECO.D.001 (SAFE vs Note vs Priced), ECO.D.002 (Lean vs BMC)
**Pack SOTA:** ECO.SOTA.001 (EdTech Seed Funding Environment (2024-2026)), ECO.SOTA.002 (Freemium Models in EdTech (2025-2026))

---

## F8: Platform (Engineer × Creation System)

**Focus:** What we use to build the ecosystem: tools, Infrastructure, and build-versus-buy decisions.

**Key questions:**
- What do we build ourselves, what do we buy, and what do we get from partners?
- What is the technical Architecture of the Creation System?
- How do we support the team's Developer Experience?
- Which automation tools do we use?

**Typical Artifacts:**
- Technology radar / ADRs for tool choices
- Build-versus-buy decisions
- Technology stack map
- Infrastructure diagram

**Typical DP Roles for this work:** R5 Architect, R6 Coder

**Pack Methods:** ECO.M.008 (Build vs Buy vs Partner Decision Framework), ECO.M.009 (Developer Experience (DX) and Integration Patterns), ECO.SOTA.004 (Composable Architecture & Low-Code/No-Code Ecosystem Tools (2025-2026))

**Link to PACK-digital-platform:** F8 describes tool choices at the ecosystem level. DP covers implementation details.

---

## F9: Team (Manager × Creation System)

**Focus:** Who builds the ecosystem: team composition, Competencies, hiring, and culture.

**Key questions:**
- What is the smallest team we need at the current stage?
- Which Competencies are critical?
- How do we attract talent, and how do we account for founder-market fit when selecting co-founders and advisors?
- How do we build our culture and make decisions?

**Typical Artifacts:**
- Org chart / team composition plan
- Hiring plan by stage
- Founder-market fit self-assessment
- Culture document / operating principles

**Typical DP Roles for this work:** M1 Ecosystem Developer

**Pack Methods:** ECO.M.015 (Team Composition for Seed-Stage Startup), ECO.M.016 (Founder-Market Fit Assessment), ECO.SOTA.007 (Remote-First Team Building (2025-2026))

---

## How to use the subroles

### Switching context

An actor takes on a subrole when they start work on a topic in that family. For example:
- “I am preparing an investor pitch” → F7 (Business) + F4 (Vision)
- “I am analyzing why users leave” → F6 (Operations) + F2 (Product)
- “I am designing an Integration for a new Component” → F5 (Architecture) + F8 (Platform)

### Multi-tagging

A task often spans 2–3 families. The `s2r_families` frontmatter field supports multiple tags.

### Link to DP Roles (cross-Pack)

ECO subroles describe **the perspective** from which an actor looks at the ecosystem. DP Roles describe **who performs** the work on the IWE Platform. The same person in Role R1 (Strategist) can work from F4 (Vision) or F7 (Business), depending on the task.

**These are independent dimensions, not a hierarchy:**
- ECO subrole = **what** I investigate or create (the ecosystem Domain)
- DP Role = **how** I do it (the Platform's tools and processes)

