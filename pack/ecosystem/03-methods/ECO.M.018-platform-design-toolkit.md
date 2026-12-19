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
source: Simone Cicero / Boundaryless PDT Framework, Boundaryless Ecosystem Canvas,
  Boundaryless Flywheel Sketching, McKinsey Ecosystem Strategy, Wardley Maps
status: active
title: Platform Design Toolkit (Boundaryless)
type: method
---

# ECO.M.018: Platform Design Toolkit (Boundaryless)

> **Purpose:** A set of canvas tools for designing ecosystem strategies, from identifying participants to mapping flywheels and control points. Use it for platforms and ecosystems, not for a single product.

---

## 1. Definition

Platform Design Toolkit (PDT) is a methodology and a set of canvases for designing platform and ecosystem strategies. Simone Cicero and the Boundaryless team developed it.

**Distinction:** PDT ≠ Lean Canvas / BMC. Lean Canvas and BMC help design the business model for *one product*. PDT helps design a *system of interactions* among several types of participants.

**Source:** [boundaryless.io/pdt-framework](https://www.boundaryless.io/pdt-framework/)

---

## Forces

_(Optional) The competing pressures the method balances._

| Force | Tension |
|-------|---------|
| Number of participant types (coverage) ↔ ease of governance | PDT limits Entities to five types (§2.2 Platform Strategy Model Canvas), but the IWE ecosystem has more actors (§5 Ecosystem Canvas). Adding more types makes governance harder (FM.PDT.005). |
| Flywheel growth ↔ protection through control points | Flywheel Sketching (§2.3) helps design self-reinforcing growth. Without Wardley control point analysis (§2.4, §5 Control Points), competitors can easily copy what drives that growth (FM.PDT.003). |
| One-off canvas exercise ↔ continuous ecosystem evolution | A canvas captures a snapshot (§2.1–2.3), but component maturity changes (§5 Control Points table: LMS is “Custom/Product” and AI is “Product/Commodity”). A static artifact goes out of date (FM.PDT.004). |

## 2. PDT Components

### 2.1 Ecosystem Canvas

Map all ecosystem participants and the value they exchange.

| Element | Question | Example (IWE) |
|---------|----------|---------------|
| **Peer Consumers** | Who consumes value? | Students, practitioners |
| **Peer Producers** | Who creates value? | Mentor Coaches, content authors |
| **Partners** | Who strengthens the platform? | LMS, AI providers |
| **Value Exchanges** | What do participants exchange? | Knowledge ↔ money, content ↔ reputation |
| **Channels** | Where does the exchange happen? | Bot, LMS, Club |

### 2.2 Platform Strategy Model Canvas

Describe how the platform creates and captures value.

| Block | Content |
|-------|---------|
| **Arena** | JTBD for the ecosystem, not for one product |
| **Entities** | Participant types (up to five) |
| **Value Propositions** | A separate value proposition for each participant type |
| **Interactions** | Key interactions among participants |
| **Channels & Context** | How and where interactions happen |
| **Governance** | Rules, trust, and quality control |
| **Key Metrics** | A North Star metric and metrics for each side |

### 2.3 Flywheel Sketching Canvas

Visualize a self-reinforcing growth loop.

```
More students → More data for the Digital Twin →
  → Better personalization → Better outcomes →
    → More word-of-mouth referrals → More students → ...
```

**Rule:** The flywheel must include a cross-side network effect: one side creates value for another.

### 2.4 Wardley Maps (Integrated Layer)

Map the value chain from the user Need to the Components. Show the maturity of each Component (genesis → custom → product → commodity).

**Use in PDT:** Identify control points: Components whose ownership gives the platform a strategic advantage.

---

## 3. PDT Process (Five Steps)

| Step | Action | Canvas |
|------|--------|--------|
| 1 | **Arena Definition** | Identify the JTBD for the ecosystem |
| 2 | **Ecosystem Mapping** | Ecosystem Canvas: participants and value exchanges |
| 3 | **Strategy Design** | Platform Strategy Model: value propositions for each side and governance |
| 4 | **Flywheel Design** | Flywheel Sketching: self-reinforcing growth loop |
| 5 | **Control Point Analysis** | Wardley Map: identify where the platform has a strategic advantage |

---

## 4. PDT vs Other Canvas Tools

| | Lean Canvas | BMC | PDT |
|---|---|---|---|
| **Scope** | One product | One business | An ecosystem (N participants) |
| **Sides** | One (customer) | One (customer + partners) | 3–5 participant types |
| **Network effects** | No | No | Built in (cross-side and same-side) |
| **Flywheel** | No | No | Yes |
| **Control points** | No | No | Yes (Wardley Maps) |
| **When to use** | A single product before product-market fit | Business model design | Platform or ecosystem strategy |

---

## 5. Application to IWE

### Ecosystem Canvas (IWE)

| Role | Who | Value received | Value created |
|------|-----|----------------|---------------|
| **Consumer** | Students, practitioners | Knowledge, skills, certification, Community | Data, feedback, payments |
| **Producer** | Mentor Coaches, authors | Income, reputation, teaching practice | Content, mentoring, expertise |
| **Partner (tech)** | AI providers, LMS | Distribution, data | Infrastructure, AI capabilities |
| **Partner (content)** | Universities, experts | A distribution platform | Courses, methodologies |
| **Platform** | IWE team | — | Orchestration, a seamless experience, governance |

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

_(Optional) Where the practitioner's attention tends to drift. Section 7 describes what can go wrong. This section describes what the practitioner tends to focus on instead._

| Bias | Direction of distortion |
|------|--------------------------|
| Filling out canvases instead of returning to the Arena | The practitioner focuses on refining the Ecosystem, Strategy, and Flywheel canvases (§2.1–2.3) and loses sight of Arena Definition: the ecosystem-level JTBD question the canvases should help answer (§3, step 1). |
| Overvaluing visible control points and undervaluing a genesis Component | During Control Point Analysis (§2.4, §5), the practitioner overestimates how defensible familiar Custom/Product Components are, such as the LMS in the table above. The Systems Thinking methodology is harder to demonstrate, but it is the real control point. |
| Counting participants instead of examining their connections | The practitioner tries to make the list of participant types complete (§2.2, “Entities,” up to five) instead of examining cross-side network effects (§2.3, Flywheel). Expanding the list distracts from what makes PDT useful (§4 table). |

## 6. Relationship to McKinsey Ecosystem Strategy

McKinsey complements PDT at the strategy level:
- **Horizontal mapping:** Map all ecosystem participants in one value chain.
- **Vertical mapping:** Map how deeply the platform integrates with each participant.
- **Control points:** Ask not just what makes the platform unique, but which positions in the value chain it can control.
- **Governance:** Take partners through Onboarding → Certification → Tiered compliance.

---

## 7. Failure modes

| ID | Mistake | Consequence |
|----|---------|-------------|
| FM.PDT.001 | Use Lean Canvas for an ecosystem | The canvas misses multi-sided dynamics and network effects. |
| FM.PDT.002 | Create an Ecosystem Canvas without a flywheel | The map is static and does not show how growth reinforces itself. |
| FM.PDT.003 | Design a flywheel without control points | Competitors can copy what drives growth. |
| FM.PDT.004 | Treat the canvas as a one-off exercise | The canvas falls out of date as the ecosystem changes. |
| FM.PDT.005 | Include too many participant types (>5) | The ecosystem becomes too complex to govern. |

---

