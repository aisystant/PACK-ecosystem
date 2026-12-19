---
created: 2026-03-24
id: ECO.M.018
last_updated: 2026-07-23
related:
- ECO.M.007
- ECO.M.002
- ECO.D.005
- ECO.M.006
s2r_families:
- F4
- F5
status: active
title: Platform Design Toolkit (Boundaryless)
type: method
---

# ECO.M.018: Platform Design Toolkit (Boundaryless)

> **Purpose:** A set of canvas tools for designing an ecosystem strategy, from identifying participants to designing flywheels and identifying control points. Use it for platforms and ecosystems, not for a single product.

---

## 1. Definition

Platform Design Toolkit (PDT) is a methodology and set of canvases for designing platform and ecosystem strategies. The Boundaryless team developed it.

**Distinction:** PDT ≠ Lean Canvas / BMC. Lean Canvas and BMC help design the business model for *one product*. PDT helps design a *system of interactions* among several types of participants.

**Source:** [boundaryless.io/pdt-framework](https://www.boundaryless.io/pdt-framework/)

---

## Forces

_(Optional)_ What competing pressures does the method balance?

| Force | Tension |
|-------|---------|
| Number of participant types (scope) ↔ manageable governance | PDT limits Entities to five types (§2.2 Platform Strategy Model Canvas), but the IWE ecosystem includes more types of actors (§5 Ecosystem Canvas). Adding more types makes governance harder (FM.PDT.005). |
| Flywheel growth ↔ protection of control points | Flywheel Sketching (§2.3) designs a self-reinforcing growth loop. Without Wardley control point analysis (§2.4, §5 Control Points), competitors can easily copy it (FM.PDT.003). |
| One-off canvas exercise ↔ an evolving ecosystem | A canvas captures a snapshot (§2.1–2.3), but component maturity changes (§5 Control Points table: LMS is Custom/Product, AI is Product/Commodity). A static Artifact becomes outdated (FM.PDT.004). |

## 2. PDT Components

### 2.1 Ecosystem Canvas

Map all ecosystem participants and their value exchanges.

| Element | Question | Example (IWE) |
|---------|----------|---------------|
| **Peer Consumers** | Who consumes value? | Students, Practitioners |
| **Peer Producers** | Who creates value? | Mentors, content authors |
| **Partners** | Who strengthens the Platform? | LMS, AI providers |
| **Value Exchanges** | What do participants exchange? | Knowledge ↔ money, content ↔ reputation |
| **Channels** | Which channels do participants use to exchange value? | Bot, LMS, Club |

### 2.2 Platform Strategy Model Canvas

Define how the Platform creates and captures value at the strategic level.

| Block | Content |
|-------|---------|
| **Arena** | JTBD at the ecosystem level, not for a single product |
| **Entities** | Participant types (up to five) |
| **Value Propositions** | A separate value proposition for each participant type |
| **Interactions** | Key interactions among participants |
| **Channels & Context** | How and where interactions happen |
| **Governance** | Rules, trust, quality control |
| **Key Metrics** | North Star metric and metrics for each side |

### 2.3 Flywheel Sketching Canvas

Visualize a self-reinforcing growth loop.

```
More students → More data for the Digital Twin →
  → Better personalization → Better outcomes →
    → More word-of-mouth referrals → More students → ...
```

**Rule:** The flywheel must include a cross-side network effect: one side creates value for another.

### 2.4 Wardley Maps (Integrated Layer)

Map the value chain from the user's Need to the components that meet it. Show each Component's maturity (genesis → custom → product → commodity).

**Use in PDT:** Identify control points: components that give you a strategic advantage if you own them.

---

## 3. PDT Process (5 Steps)

| Step | Action | Canvas |
|------|--------|--------|
| 1 | **Arena Definition** | Define the JTBD at the ecosystem level |
| 2 | **Ecosystem Mapping** | Ecosystem Canvas: participants and exchanges |
| 3 | **Strategy Design** | Platform Strategy Model: value propositions for each side and governance |
| 4 | **Flywheel Design** | Flywheel Sketching: self-reinforcing loop |
| 5 | **Control Point Analysis** | Wardley Map: identify where you have a strategic advantage |

---

## 4. PDT vs. Other Canvas Tools

| | Lean Canvas | BMC | PDT |
|---|---|---|---|
| **Scope** | 1 product | 1 business | Ecosystem (N participants) |
| **Sides** | 1 (customer) | 1 (customer + partners) | 3–5 participant types |
| **Network effects** | No | No | Built in (cross-side, same-side) |
| **Flywheel** | No | No | Yes |
| **Control points** | No | No | Yes (Wardley Maps) |
| **When to use** | A single product before product-market fit | Business model design | Platform or ecosystem strategy |

---

## 5. Applying PDT to IWE

### Ecosystem Canvas (IWE)

| Role | Who | Value they receive | Value they create |
|------|-----|--------------------|-------------------|
| **Consumer** | Students, Practitioners | Knowledge, Skills, certification, Community | Data, feedback, fees |
| **Producer** | Mentors, authors | Income, reputation, teaching practice | Content, mentoring, expertise |
| **Partner (tech)** | AI providers, LMS | Distribution, data | Infrastructure, AI capabilities |
| **Partner (content)** | Universities, experts | Distribution Platform | Courses, methodologies |
| **Platform** | IWE team | — | Orchestration, smooth interactions, governance |

### Control Points (Wardley)

| Component | Maturity | Control? |
|-----------|----------|----------|
| Systems Thinking methodology | Genesis/Custom | ✅ **Core differentiator** |
| Digital Twin | Custom | ✅ **Proprietary data moat** |
| LMS (Aisystant) | Custom/Product | ⚠️ Partial |
| AI/LLM | Product/Commodity | ❌ Buy/Partner |
| Community (Discourse) | Commodity | ❌ Buy |
| Identity (Ory) | Commodity | ❌ Buy |

---

## Bias-Annotation

_(Optional)_ Where does the Practitioner's attention tend to drift? Section 7 covers what goes wrong. This section covers what draws attention away from the task.

| Bias | Direction of distortion |
|------|--------------------------|
| Filling in canvases instead of revisiting the Arena | The Practitioner focuses on detailing the Ecosystem, Strategy, and Flywheel canvases (§2.1–2.3) and loses sight of Arena Definition, the ecosystem-level JTBD question (§3, Step 1) that the canvases help answer. |
| Overrating visible control points and underrating the genesis-stage Component | During Control Point Analysis (§2.4, §5), the Practitioner overestimates how defensible familiar Custom/Product components are, such as the LMS in the table above. They underestimate the genesis-stage Component, the Systems Thinking methodology. It is harder to demonstrate, but it is a genuine control point. |
| Prioritizing the number of participants over the connections between them | The Practitioner focuses on completing the list of participant types (§2.2, Entities, up to five) rather than on the cross-side network effects between them (§2.3 Flywheel). Expanding the list distracts from what makes PDT valuable (see the table in §4). |

## 6. Relationship to McKinsey Ecosystem Strategy

McKinsey complements PDT at the strategic level:
- **Horizontal mapping:** Map all ecosystem participants in one value chain.
- **Vertical mapping:** Map the depth of Integration with each participant.
- **Control points:** Ask not just "What makes us unique?" but "Which positions in the value chain can we control?"
- **Governance:** Move partners through Onboarding → Certification → Tiered compliance.

---

## 7. Failure modes

| ID | Mistake | Consequence |
|----|---------|-------------|
| FM.PDT.001 | Use Lean Canvas for an ecosystem | The canvas misses interactions across sides and network effects. |
| FM.PDT.002 | Create an Ecosystem Canvas without a flywheel | The canvas gives you a static map, but no self-reinforcing growth loop. |
| FM.PDT.003 | Design a flywheel without control points | Competitors can copy the growth loop. |
| FM.PDT.004 | Treat the canvas as a one-off exercise | The ecosystem changes, and the canvas becomes outdated unless you update it. |
| FM.PDT.005 | Include too many participant types (>5) | The added complexity makes governance unmanageable. |

---

> Card format Template: `SPF/pack-template/03-methods/_method-card-template.md`.

